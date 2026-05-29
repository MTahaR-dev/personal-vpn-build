# Production Deployment — DigitalOcean

This document records the deployment of the WireGuard VPN (built and validated locally in the [main README](../README.md)) to a real cloud server on DigitalOcean. Where the local build was an educational showcase running entirely on one machine, this deployment is a live, hardened, full‑tunnel VPN that routes real internet traffic through a remote server in another country — with leak protection verified by test.

> **Operational note:** The server's public IP address and the custom SSH port have been redacted in this document (`[SERVER_IP]`, `[CUSTOM_SSH_PORT]`) as a matter of basic operational hygiene — there is no reason to advertise a live endpoint in public documentation. Some proof screenshots predate this decision and may show these values.

---

## Goal of This Phase

The local build proved I understood the mechanics — tunnel, keys, NAT, IP forwarding — but it could not provide real privacy, because the server and client lived on the same machine behind my own ISP. The objective of this phase was to deploy the same architecture to a remote cloud server so that:

- All client traffic exits from a server in a different country.
- My ISP sees only encrypted UDP to a single remote endpoint — not the sites I visit or the DNS queries I make.
- The server is hardened to a standard appropriate for a host exposed to the public internet.
- Leak vectors (DNS, WebRTC, IPv6) are explicitly closed and **verified**, not assumed.

Infrastructure cost was covered by GitHub Student Pack credits ($200) plus a trial credit, against a $6/month droplet.

---

## Production Architecture

```
        Lahore, Pakistan                         Singapore (SGP1)
 ┌──────────────────────────┐            ┌──────────────────────────────┐
 │      Windows Client       │            │   DigitalOcean Droplet        │
 │   WireGuard (10.0.0.2)    │            │   Ubuntu 22.04 LTS            │
 │   Kill-switch enabled     │            │   WireGuard wg0 (10.0.0.1)    │
 └────────────┬─────────────┘            │   Listen: UDP 51820           │
              │                          └──────────────┬───────────────┘
              │  Encrypted WireGuard tunnel             │
              │  (ChaCha20-Poly1305 over UDP)           │ IP forwarding
              │                                         │ + iptables NAT
   ┌──────────▼───────────┐                             │ (MASQUERADE on eth0)
   │   Pakistani ISP       │   sees only encrypted      ▼
   │   (PTCL / Nayatel...) │   UDP to [SERVER_IP]   ┌─────────────┐
   └──────────────────────┘                         │  Internet   │
                                                     │ (exits as   │
   Websites see the Singapore IP, not the real one.  │ Singapore IP)│
                                                     └─────────────┘
```

**Traffic path:** every packet from the Windows machine is encrypted, sent over the ISP as ordinary UDP to the Singapore droplet, decrypted there, source‑rewritten via NAT, and forwarded to the internet through `eth0`. Replies return the same way. Because `AllowedIPs = 0.0.0.0/0`, *all* IPv4 traffic — including DNS — is captured by the tunnel.

---

## What Changed From the Local Build

The configuration approach carried over directly from the local VM, but four things had to change for production. These are called out explicitly so the differences from the local sections of the main README are clear and intentional.

| Aspect | Local Build (VM) | Production (DigitalOcean) |
| --- | --- | --- |
| Public interface | `enp0s3` (VirtualBox NAT adapter) | `eth0` (DigitalOcean's interface) |
| Client `Endpoint` | `127.0.0.1:51820` (loopback) | `[SERVER_IP]:51820` (real public IP) |
| Client `AllowedIPs` | `10.0.0.1/32` (server only) | `0.0.0.0/0` (full tunnel — all traffic) |
| NAT persistence | Manual `iptables` command | `PostUp`/`PostDown` in `wg0.conf` (survives reboot) |

The interface change is the single most important one: copying the local NAT rule verbatim would have referenced `enp0s3`, which does not exist on the droplet, and NAT would have failed silently. The correct interface was confirmed with `ip route | grep default` before writing the rule.

---

## Phase 1 — Provisioning the Droplet

A Basic droplet was created with the following specification:

- **Region:** Singapore (SGP1) — a major internet hub with strong international peering and low latency to South Asia, chosen for connection quality rather than any single factor.
- **Image:** Ubuntu 22.04 LTS — deliberately matching the local build environment for consistency.
- **Size:** Basic / Regular, 1 GB RAM / 1 vCPU — more than sufficient; WireGuard is extremely lightweight.
- **Authentication:** an **ed25519 SSH key** added at creation time. No root password was ever generated or emailed, which eliminates password‑based attacks on the root account from the outset.

[![DigitalOcean droplet active](https://github.com/MTahaR-dev/personal-vpn-build/raw/main/images/DO_DROPLET_ACTIVE.PNG)](https://github.com/MTahaR-dev/personal-vpn-build/blob/main/images/DO_DROPLET_ACTIVE.PNG)
*Droplet running: Ubuntu 22.04 LTS in the SGP1 (Singapore) region, $6/month tier.*

---

## Phase 2 — Server Hardening

Before installing anything, the server was hardened. The guiding principle throughout this phase was **never disabling a working access method until a replacement was proven** — every lockdown step was validated in a second, independent SSH session before the original was closed.

### 2.1 Patch the system

```bash
apt update && apt upgrade -y
```

This pulled 96 pending updates (81 security). A kernel upgrade required a reboot, after which `uname -r` confirmed the new kernel was loaded.

### 2.2 Create a non‑root user

Operating as `root` for daily administration is unnecessarily dangerous. A standard user with `sudo` rights was created and given the SSH key:

```bash
adduser taha
usermod -aG sudo taha
cp -r /root/.ssh /home/taha/
chown -R taha:taha /home/taha/.ssh
chmod 700 /home/taha/.ssh
chmod 600 /home/taha/.ssh/authorized_keys
```

Login as `taha` (and `sudo` access) was confirmed in a separate session **before** proceeding.

### 2.3 Lock down SSH

`/etc/ssh/sshd_config` was edited to disable root login, disable password authentication entirely, and move SSH off the default port:

```
Port [CUSTOM_SSH_PORT]
PermitRootLogin no
PasswordAuthentication no
```

The drop‑in directory `/etc/ssh/sshd_config.d/` was also checked, since cloud images sometimes place an overriding `PasswordAuthentication yes` there — in this case it already enforced `no`, so there was no conflict. The configuration was syntax‑checked with `sshd -t` before any restart.

### 2.4 Firewall (UFW)

The firewall was configured so that the new SSH port and the WireGuard port were explicitly allowed **before** UFW was enabled, avoiding the classic self‑lockout:

```bash
ufw allow [CUSTOM_SSH_PORT]/tcp
ufw allow 51820/udp
ufw allow OpenSSH          # temporary — port 22 kept open until the new port was verified
ufw enable
```

Only after confirming a working login on the new port was the temporary port‑22 rule removed:

```bash
ufw delete allow OpenSSH
```

[![UFW firewall status](https://github.com/MTahaR-dev/personal-vpn-build/raw/main/images/UFW_STATUS.PNG)](https://github.com/MTahaR-dev/personal-vpn-build/blob/main/images/UFW_STATUS.PNG)
*Final firewall state: only the custom SSH port (TCP) and WireGuard (UDP 51820) are open. Port 22 has been removed.*

[![Hardened SSH login](https://github.com/MTahaR-dev/personal-vpn-build/raw/main/images/SSH_HARDENED_LOGIN.PNG)](https://github.com/MTahaR-dev/personal-vpn-build/blob/main/images/SSH_HARDENED_LOGIN.PNG)
*Logging in as the non‑root user `taha` over the custom SSH port using the ed25519 key — root login and password authentication are disabled, so this key‑based login on the non‑default port is now the only way in.*

### 2.5 Automatic security updates

```bash
apt install unattended-upgrades -y
dpkg-reconfigure --priority=low unattended-upgrades
```

This keeps security patches applied without manual intervention, so the box does not drift out of date between maintenance sessions.

---

## Phase 3 — WireGuard Server Configuration

### 3.1 Install and generate keys

```bash
apt install wireguard -y
cd /etc/wireguard
umask 077        # any file created now is 600 (owner-only) by default
wg genkey | tee server_private.key | wg pubkey > server_public.key
```

`umask 077` ensures the private key is created with restrictive permissions from the moment it exists, rather than being tightened afterwards.

### 3.2 Server configuration (`/etc/wireguard/wg0.conf`)

```ini
[Interface]
Address = 10.0.0.1/24
ListenPort = 51820
PrivateKey = [SERVER_PRIVATE_KEY]

PostUp = iptables -A FORWARD -i %i -j ACCEPT; iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE
PostDown = iptables -D FORWARD -i %i -j ACCEPT; iptables -t nat -D POSTROUTING -o eth0 -j MASQUERADE

[Peer]
PublicKey = [CLIENT_PUBLIC_KEY]
AllowedIPs = 10.0.0.2/32
```

The `PostUp`/`PostDown` rules apply NAT automatically when the interface comes up and remove it on shutdown, so the rules survive reboots — an improvement over the manual `iptables` command used in the local build. Note the interface is `eth0`, not the VM's `enp0s3`.

### 3.3 Enable IP forwarding (persistent)

```bash
# uncomment net.ipv4.ip_forward=1 in /etc/sysctl.conf, then:
sysctl -p
# -> net.ipv4.ip_forward = 1
```

### 3.4 Bring the tunnel up and enable on boot

```bash
wg-quick up wg0
systemctl enable wg-quick@wg0    # auto-start on every reboot
wg show
```

[![Server WireGuard status](https://github.com/MTahaR-dev/personal-vpn-build/raw/main/images/SERVER_WG_SHOW.png)](https://github.com/MTahaR-dev/personal-vpn-build/blob/main/images/SERVER_WG_SHOW.png)
*Interface `wg0` is up and listening on UDP 51820, with the Windows client registered as a peer (allowed IP `10.0.0.2/32`). The NAT MASQUERADE rule is applied on `eth0`.*

---

## Phase 4 — Windows Client Setup

The official WireGuard for Windows GUI was used. Creating an *empty tunnel* auto‑generates a keypair; the generated public key was then registered on the server as the `[Peer]` shown above.

### Client configuration

```ini
[Interface]
PrivateKey = [CLIENT_PRIVATE_KEY]
Address = 10.0.0.2/24
DNS = 8.8.8.8, 8.8.4.4

[Peer]
PublicKey = [SERVER_PUBLIC_KEY]
Endpoint = [SERVER_IP]:51820
AllowedIPs = 0.0.0.0/0
PersistentKeepalive = 25
```

Key points:

- **`DNS = 8.8.8.8, 8.8.4.4`** forces DNS resolution through the tunnel. Without this line the VPN would still work, but DNS queries would leak to the ISP — defeating much of the point.
- **`AllowedIPs = 0.0.0.0/0`** routes *all* IPv4 traffic through the tunnel (full tunnel).
- **`PersistentKeepalive = 25`** keeps the tunnel alive through NAT and stateful firewalls.
- **Kill switch:** the GUI's *"Block untunneled traffic"* option was enabled, so traffic is dropped — rather than leaking — if the tunnel ever drops. This also blocks any stray IPv6 at the client.

[![WireGuard client active](https://github.com/MTahaR-dev/personal-vpn-build/raw/main/images/CLIENT_ACTIVE.PNG)](https://github.com/MTahaR-dev/personal-vpn-build/blob/main/images/CLIENT_ACTIVE.PNG)
*Tunnel active: a recent handshake and incrementing transfer counters confirm a live, bidirectional encrypted connection to the Singapore server.*

---

## Phase 5 — Verification & Leak Testing

A VPN is only as good as its leak surface. Each vector was tested with the tunnel active.

### 5.1 IP change

The public IP, as seen by the wider internet, became the Singapore droplet's address — confirming full‑tunnel routing.

[![Public IP shows Singapore](https://github.com/MTahaR-dev/personal-vpn-build/raw/main/images/IP_SINGAPORE.PNG)](https://github.com/MTahaR-dev/personal-vpn-build/blob/main/images/IP_SINGAPORE.PNG)
*Public IP geolocates to Singapore, ISP "DigitalOcean, LLC" — the real Pakistani IP is no longer visible to websites.*

### 5.2 DNS leak test

Every resolver returned by the DNS leak test belonged to Google and was located in Singapore. No Pakistani ISP resolver appeared — confirming DNS queries travel through the tunnel.

[![DNS leak test passed](https://github.com/MTahaR-dev/personal-vpn-build/raw/main/images/DNS_LEAK_PASS.PNG)](https://github.com/MTahaR-dev/personal-vpn-build/blob/main/images/DNS_LEAK_PASS.PNG)
*All detected DNS servers are Google / Singapore. No DNS leak.*

### 5.3 WebRTC & IPv6 leak test

WebRTC exposed only the Singapore IP — not the real one — and IPv6 was not detected at all.

[![WebRTC and IPv6 leak tests passed](https://github.com/MTahaR-dev/personal-vpn-build/raw/main/images/LEAK_TEST_PASS.PNG)](https://github.com/MTahaR-dev/personal-vpn-build/blob/main/images/LEAK_TEST_PASS.PNG)
*WebRTC public IP resolves to the Singapore server; IPv6 reports "not detected." Both leak vectors closed.*

#### A note on IPv6

IPv6 was deliberately **disabled on the droplet**. With a full tunnel defined only for IPv4 (`0.0.0.0/0`), any IPv6 traffic would otherwise bypass the tunnel and expose the real address — a common and easily‑missed leak. The risk is closed on two layers: the server has no IPv6 to route to, and the client kill switch blocks any untunneled IPv6 at the source. The "not detected" result above confirms it. Full dual‑stack IPv6 support (tunnelling `::/0` properly) is noted as a planned enhancement.

### 5.4 Toggle test

Deactivating the tunnel restored the real Pakistani IP; reactivating returned the Singapore IP. This confirms clean, predictable on/off behaviour.

### 5.5 Throughput

A speed test was run with the tunnel active to gauge the real‑world performance cost. Routing all traffic through an encrypted tunnel to another country inevitably adds some overhead — each packet is encrypted, sent to Singapore, decrypted, and forwarded — so a modest reduction from the unprotected baseline is expected and normal. The limiting factor is the international link between the ISP and Singapore rather than the droplet itself, which has ample bandwidth.

[![Speed test through the VPN](https://github.com/MTahaR-dev/personal-vpn-build/raw/main/images/SPEED_TEST.PNG)](https://github.com/MTahaR-dev/personal-vpn-build/blob/main/images/SPEED_TEST.PNG)
*Throughput measured with the tunnel active. Performance is well within the expected range for a full tunnel routed Pakistan → Singapore.*

### Verification summary

| Vector | Expected (protected) | Result |
| --- | --- | --- |
| Public IPv4 | Singapore / DigitalOcean | ✅ Pass |
| DNS resolvers | Through tunnel (Google/SG) | ✅ Pass |
| WebRTC | Tunnel IP only | ✅ Pass |
| IPv6 | Not detected / blocked | ✅ Pass |
| Tunnel toggle | Clean real↔Singapore switch | ✅ Pass |

---

## Security Threat Model & Mitigations

The deployment was hardened against seven realistic threats for a personally‑operated, internet‑exposed VPN:

| # | Threat | Mitigation |
| --- | --- | --- |
| 1 | Weak SSH credentials | ed25519 key‑only auth; password authentication and root login disabled; no root password ever set |
| 2 | Outdated software | Full patch on provision + `unattended-upgrades` for ongoing security updates |
| 3 | DNS leaks | DNS set in client config to route through the tunnel; verified clean |
| 4 | WebRTC leaks | Client kill switch ("block untunneled traffic"); verified tunnel IP only |
| 5 | Lost / stolen device | Full‑disk encryption (BitLocker) and a login password on the client machine |
| 6 | Key management hygiene | `umask 077` + `chmod 600` on all private keys; `.gitignore` prevents keys from ever reaching the repo |
| 7 | Server hardening | Non‑root sudo user, UFW limited to required ports, custom SSH port, key‑only access |

Threats explicitly considered **out of scope** for normal personal use (e.g. datacenter‑level traffic capture or provider‑side surveillance) are not addressed here, as they fall outside a realistic threat model for this use case.

---

## Issues Encountered & Resolved

Real problems hit during deployment and how they were diagnosed and fixed — included because the debugging is as much a part of the work as the result.

**1. `ssh-keygen` rejected the command.**
The comment flag was written as `-c"vpn-do"` with no space, which collided with another option (`Can only have one of -p and -c`). Fixed by using the correct syntax with a space and capital flag: `ssh-keygen -t ed25519 -C "vpn-do"`.

**2. `rsync` not present on the droplet.**
The intended `rsync` command to copy the SSH key reported an "unknown option" error — the tool simply was not installed on the minimal image. Resolved by using `cp -r` plus explicit `chown`/`chmod` instead, avoiding an unnecessary package install.

**3. `Permission denied (publickey)` when logging in as the new user.**
The key file was present and correct, but login still failed. The cause was traced via the home directory's permissions: `/home/taha` had become `drw-------` (no execute bit), so SSH could not traverse into it to read `.ssh/authorized_keys`. This was the result of a malformed earlier command applying the wrong mode to the directory. Fixed with `chmod 755 /home/taha`, after which key login worked. *Lesson: verify the actual filesystem state with `ls -ld` rather than trusting that a command "ran without error."*

**4. SSH session reset the moment the VPN connected.**
On activating the tunnel, the existing SSH session dropped with `Connection reset`. This is expected, not a fault: `AllowedIPs = 0.0.0.0/0` reroutes *all* client traffic — including the SSH session itself — into the tunnel, breaking the original connection. Server administration while the VPN is active is therefore done either by deactivating the tunnel first, or by SSHing to the server's internal tunnel address (`10.0.0.1`), which travels through the tunnel and remains reachable.

---

## Status & Next Steps

**Status:** Live and verified. A hardened WireGuard VPN on DigitalOcean (Singapore) carries all Windows client traffic, encrypted with ChaCha20‑Poly1305, with DNS, WebRTC, and IPv6 leaks confirmed closed.

**Planned enhancements** (post‑finals):

- Multi‑client provisioning with an automation script for adding peers.
- Self‑hosted DNS (Pi‑hole) on the server, replacing the public resolver and adding network‑wide ad‑blocking.
- Monitoring with Prometheus + Grafana.
- Full dual‑stack IPv6 support, tunnelling `::/0` correctly.
- Infrastructure‑as‑code (Terraform) to make the whole deployment reproducible.
- Controlled, private rollout to a small group of trusted users for real‑world load and key‑management‑at‑scale experience (non‑commercial).

---

*Part of the [personal-vpn-build](../README.md) project — Muhammad Taha Rashid, BSCS @ UMT, Lahore.*
