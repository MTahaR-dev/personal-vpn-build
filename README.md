# Personal VPN Build

A self-hosted VPN built from scratch to understand network security, cryptography, and Linux system administration at a fundamental level. This repository documents the complete journey — from understanding network blocking to deploying a working encrypted tunnel.

---

## Table of Contents

1. project-overview
2. architecture
3. what-i-learned
4. network-fundamentals
5. cryptography--vpn-theory
6. linux-setup--commands
7. wireguard-configuration
8. ip-forwarding--nat
9. testing--verification

---

## Project Overview

### Goal

Build a fully functional VPN from the ground up to learn how modern VPN protocols actually work — not just install one and call it a day.

### What I Built

A working WireGuard VPN with:
- Server and client running on Ubuntu 22.04 LTS
- End-to-end encryption using elliptic curve cryptography
- IP forwarding and NAT configured for full internet routing
- Verified with ICMP, HTTP, and external DNS traffic through the encrypted tunnel

### Environment

- **Host OS:** Windows 10 (Taha PC: Ryzen 5 5600, RTX 3060 Ti, 8GB RAM)
- **Virtualization:** Oracle VirtualBox
- **Guest OS:** Ubuntu 22.04 LTS Server
- **VPN Protocol:** WireGuard
- **Networking:** NAT, iptables, IP forwarding

---

## Architecture

```
┌────────────────────────────────────────────────────────┐
│              Windows Host (Beast PC)                   │
│  ┌──────────────────────────────────────────────────┐  │
│  │           Ubuntu 22.04 LTS VM                    │  │
│  │                                                  │  │
│  │   ┌──────────────┐         ┌──────────────┐      │  │
│  │   │ WireGuard    │         │ WireGuard    │      │  │
│  │   │ Server (wg0) │◄───────►│ Client       │      │  │
│  │   │ 10.0.0.1/24  │ Tunnel  │ 10.0.0.2/32  │      │  │
│  │   │ Port: 51820  │         │              │      │  │
│  │   └──────┬───────┘         └──────────────┘      │  │
│  │          │                                       │  │
│  │          │ IP Forwarding + NAT                   │  │
│  │          ▼                                       │  │
│  │   ┌──────────────┐                               │  │
│  │   │ enp0s3       │ (External Network Interface)  │  │
│  │   └──────┬───────┘                               │  │
│  └──────────┼───────────────────────────────────────┘  │
│             │                                          │
└─────────────┼──────────────────────────────────────────┘
              │
              ▼
       ┌─────────────┐
       │  Internet   │
       │  (8.8.8.8)  │
       └─────────────┘
```

### How Traffic Flows

1. **Client** generates a packet destined for the internet (e.g., 8.8.8.8)
2. **WireGuard** on the client encrypts the packet and sends it through the tunnel
3. **Server** receives the encrypted packet, decrypts it
4. **IP Forwarding** allows the server to forward the packet to the external interface
5. **iptables MASQUERADE** rewrites the source IP from 10.0.0.2 to the server's real IP
6. **Response** comes back to the server
7. **NAT** rewrites the destination back to 10.0.0.2
8. **WireGuard** encrypts the response and sends it through the tunnel back to the client

---

## What I Learned

### Network Fundamentals
- How ISPs implement content blocking at multiple layers (DNS, IP, DPI)
- Difference between DNS blocking, IP blocking, and Deep Packet Inspection
- How NAT (Network Address Translation) works in practice
- CIDR notation and subnetting (/24, /32 explained)
- Routing tables and how packets are directed

### Cryptography
- Public-key vs symmetric encryption
- Symmetric encryption with ChaCha20-Poly1305 (WireGuard's single, fixed cipher)
- Perfect Forward Secrecy through session key rotation
- How key exchanges create secure communication channels
- Why private keys must be protected (chmod 600)

### Linux System Administration
- File permissions and ownership (chmod, chown)
- Package management with apt
- Network interface management (ip, ifconfig, ss)
- Process and service management (systemctl, ps)
- Text editing in terminal (nano)
- Working with sudo and root privileges

### WireGuard Specific
- Generating and managing key pairs (wg genkey, wg pubkey)
- Writing valid configuration files
- The [Interface] and [Peer] sections explained
- Endpoint configuration and key exchange process
- Starting and stopping tunnels with wg-quick

### Advanced Networking
- IP Forwarding (`net.ipv4.ip_forward`)
- iptables NAT rules (POSTROUTING, MASQUERADE)
- Why private IPs (10.0.0.0/24) need NAT to reach the internet
- Diagnosing routing conflicts (RTNETLINK errors)

---

## 01 - Network Fundamentals

### How ISPs Block Content

ISPs (like PTCL in Pakistan) can block content at multiple network layers:

#### Layer 1: DNS Blocking
- ISP's DNS server refuses to resolve blocked domain names
- Example: `XYZ.com` → "No such host"
- **Bypass:** Use external DNS like Google (8.8.8.8) or Cloudflare (1.1.1.1)

#### Layer 2: IP Blocking
- Border gateways drop packets destined for blocked IP addresses
- Even if you know the IP, you can't reach it
- **Bypass:** Requires a VPN to route through unblocked servers

#### Layer 3: Deep Packet Inspection (DPI)
- ISP inspects packet contents and patterns
- Can detect VPN traffic by signature
- **Bypass:** WireGuard's encrypted UDP traffic looks generic

### What I Verified

I tested DNS blocking on my own connection using a generic restricted domain:

```bash
# Using ISP's DNS - blocked
nslookup xyz.com 192.168.10.1
# Returns: no such host

# Using Google's DNS - works
nslookup xyz.com 8.8.8.8
# Returns: [resolved IP]

# Can ping the IP directly - works
ping [resolved IP]
# 0% packet loss
```

**Conclusion:** ISP-level blocking is often primarily DNS-based, with some IP blocking at higher layers. Understanding these mechanisms is fundamental to network security — it's the same knowledge used by network engineers, security researchers, and infrastructure teams to design and audit corporate networks.

### CIDR Notation Reference

| Notation | Subnet Mask | Hosts | Use Case |
|----------|-------------|-------|----------|
| /24 | 255.255.255.0 | 256 | Server subnet (manages multiple clients) |
| /32 | 255.255.255.255 | 1 | Single host (specific client) |
| /16 | 255.255.0.0 | 65,536 | Large network |

In my setup:
- Server: `10.0.0.1/24` (manages whole subnet)
- Client: `10.0.0.2/32` (single IP only)

---

## 02 - Cryptography & VPN Theory

### Why WireGuard?

| Feature | WireGuard | OpenVPN |
|---------|-----------|---------|
| Code Size | ~4,000 lines | ~600,000 lines |
| Speed | Very fast | Slower |
| Encryption | Modern (ChaCha20) | Configurable |
| Key Exchange | 1 round-trip | Multiple round-trips |
| Audit Surface | Small, auditable | Large |

### Public-Key Cryptography

WireGuard uses **elliptic curve cryptography** instead of RSA:

```
Server has:
  - Private Key (secret) 🔐
  - Public Key (shareable) 🔑

Client has:
  - Private Key (secret) 🔐
  - Public Key (shareable) 🔑

Handshake:
  1. Client sends its public key to server
  2. Server checks against its [Peer] list
  3. Both derive a shared session key
  4. All traffic encrypted with session key
```

### Perfect Forward Secrecy

- Session keys are derived from public keys + ephemeral data
- Keys rotate frequently (every few minutes)
- If today's session key is compromised, yesterday's traffic stays secure

### Encryption Choice

WireGuard uses **ChaCha20-Poly1305** for symmetric encryption — and unlike OpenVPN, this is **not** configurable. WireGuard deliberately ships a single, modern cipher suite to keep its attack surface small and eliminate cipher-negotiation downgrade attacks entirely.

Importantly, WireGuard does **not** support AES at all. On CPUs with AES-NI hardware acceleration (like my Ryzen 5 5600), AES-GCM can be marginally faster — but WireGuard's designers chose ChaCha20-Poly1305 because it delivers consistent, high performance across *all* hardware, including mobile and embedded devices without AES-NI, with no measurable security trade-off. For a VPN meant to run anywhere, that hardware-independent consistency matters more than a CPU-specific speed edge. Understanding *why* a protocol fixes its cipher — rather than leaving it negotiable — is itself a meaningful security lesson.

---

## 03 - Linux Setup & Commands

### Why Ubuntu 22.04 LTS?

- **LTS (Long Term Support):** Stable, supported until 2027
- **Wide WireGuard support:** Native kernel module
- **Industry standard:** Same OS used in production DigitalOcean droplets

### Initial Setup Process

1. Downloaded Ubuntu 22.04.6 LTS Server ISO from `releases.ubuntu.com/jammy/`
2. Created VirtualBox VM with:
   - 3GB RAM
   - 3 CPU cores
   - 30GB VDI disk
   - NAT network adapter (isolated for safe learning)
3. Completed installation with username `taha`
4. Logged in and updated the system

### Linux Commands I Used

#### File Navigation
```bash
pwd                     # Show current directory
cd ~                    # Go to home directory
cd /etc/wireguard       # Go to specific directory
ls -la                  # List all files with details
```

#### File Management
```bash
mkdir -p vpn-project/keys           # Create nested directories
cp source.txt dest.txt              # Copy file
mv oldname.txt newname.txt          # Rename/move
rm file.txt                         # Delete file
cat file.txt                        # View file contents
```

#### Permissions (Critical for Security)
```bash
chmod 600 private_key.txt           # Owner read/write only (PRIVATE KEYS)
chmod 644 public_key.txt            # Owner write, everyone read
chmod 755 script.sh                 # Owner rwx, others read/execute
```

**Why 600 matters:** Private keys must be unreadable to other users. WireGuard refuses to load world-readable configs.

#### Package Management
```bash
sudo apt update                              # Update package list
sudo apt install wireguard wireguard-tools   # Install WireGuard
wg --version                                  # Verify installation
```

#### Networking Diagnostics
```bash
ip addr                 # Show all network interfaces
ip route                # Show routing table
ss -tlnp | grep 51820   # Check TCP listeners on port 51820
ss -ulnp | grep 51820   # Check UDP listeners on port 51820
```

#### Service Management
```bash
sudo systemctl start service        # Start service
sudo systemctl enable service       # Auto-start on boot
sudo systemctl status service       # Check status
```

---

## 04 - WireGuard Configuration

### Step 1: Generate Cryptographic Keys

```bash
cd ~/vpn-project/keys
umask 077

# Server keys
wg genkey | tee server_private.key | wg pubkey > server_public.key

# Client keys
wg genkey | tee client_private.key | wg pubkey > client_public.key

# Verify
ls -la
```

Output shows 4 keys with `-rw-------` permissions (chmod 600), exactly what we want for private keys.

![Keys Generated with Proper Permissions](images/KEYS_AND_PERMISSIONS.PNG)
*All 4 keys generated with `-rw-------` (chmod 600) permissions — readable only by owner*

```bash
cat server_private.key
cat server_public.key
cat client_private.key
cat client_public.key
```

*Private keys are intentionally not shown in screenshots for security reasons. Public keys are visible in the configuration screenshots below.*

### Step 2: Create Server Configuration

Located at `/etc/wireguard/wg0.conf`:

```ini
[Interface]
PrivateKey = [SERVER_PRIVATE_KEY]
Address = 10.0.0.1/24
ListenPort = 51820

[Peer]
PublicKey = [CLIENT_PUBLIC_KEY]
AllowedIPs = 10.0.0.2/32
```

**Configuration Breakdown:**

| Field | Purpose |
|-------|---------|
| `[Interface]` | "This is the server's identity" |
| `PrivateKey` | Server's secret key (decrypts incoming traffic) |
| `Address` | Server's virtual IP (10.0.0.1) with /24 subnet |
| `ListenPort` | UDP port to listen on (51820 is WireGuard default) |
| `[Peer]` | "Approved client information" |
| `PublicKey` | Client's public key (server uses to encrypt outgoing) |
| `AllowedIPs` | Which IP this client can use (10.0.0.2 only) |

Lock down permissions:
```bash
sudo chmod 600 /etc/wireguard/wg0.conf
```

![Server Configuration in nano](images/WG0_NANO_BLURRED.png)
*Server WireGuard config file (wg0.conf) — PrivateKey value blurred for security*

### Step 3: Create Client Configuration

Located at `~/vpn-project/keys/client.conf`:

```ini
[Interface]
PrivateKey = [CLIENT_PRIVATE_KEY]
Address = 10.0.0.2/32

[Peer]
PublicKey = [SERVER_PUBLIC_KEY]
Endpoint = 127.0.0.1:51820
AllowedIPs = 10.0.0.1/32
PersistentKeepalive = 25
```

**Configuration Breakdown:**

| Field | Purpose |
|-------|---------|
| `PrivateKey` | Client's secret key (different from server's) |
| `Address` | Client's virtual IP (10.0.0.2) |
| `PublicKey` | Server's public key (under [Peer]) |
| `Endpoint` | Where to connect (localhost for local test, real IP for production) |
| `AllowedIPs` | Routes through tunnel (just the server initially) |
| `PersistentKeepalive` | Keep connection alive (every 25 seconds) |

```bash
chmod 600 ~/vpn-project/keys/client.conf
```

![Client Configuration in nano](images/CLIENT_NANO_BLURRED.png)
*Client WireGuard config file (client.conf) — PrivateKey value blurred for security*

### Step 4: Start the Server

```bash
sudo wg-quick up /etc/wireguard/wg0.conf
```

Expected output:
```
[#] ip link add wg0 type wireguard
[#] wg setconf wg0 /dev/fd/63
[#] ip -4 address add 10.0.0.1/24 dev wg0
[#] ip link set mtu 1420 up dev wg0
```

![Server Startup](images/VPN_UP.PNG)
*WireGuard server successfully started — interface wg0 created, IP assigned, MTU set*

### Step 5: Verify Server is Running

```bash
sudo wg show
```

Expected output:
```
interface: wg0
  public key: [SERVER_PUBLIC_KEY]
  private key: (hidden)
  listening port: 51820

peer: [CLIENT_PUBLIC_KEY]
  allowed ips: 10.0.0.2/32
```

![Server WireGuard Status](images/SERVER_UP_SHOW_ALL.PNG)
*Server interface (wg0) running on port 51820 with configured peer recognized*

```bash
ip addr show wg0
```

Expected output shows the `wg0` interface UP with IP `10.0.0.1/24`.

```bash
ss -ulnp | grep 51820
```

Expected output shows WireGuard listening on UDP port 51820 (both IPv4 and IPv6).

### Step 6: Start the Client

```bash
sudo wg-quick up ~/vpn-project/keys/client.conf
```

Expected output:
```
[#] ip link add client type wireguard
[#] wg setconf client /dev/fd/63
[#] ip -4 address add 10.0.0.2/32 dev client
[#] ip link set mtu 65456 up dev client
[#] ip -4 route add 10.0.0.1/32 dev client
```

*Client tunnel startup confirmed in the next screenshot showing both interfaces active.*

### Step 7: Verify Both Interfaces

```bash
sudo wg show all
```

Expected output shows BOTH `wg0` (server) and `client` (client) interfaces with active peers.

![Both Interfaces Connected](images/CLIENT_UP_SHOW_ALL.PNG)
*Both server (wg0) and client interfaces active — bidirectional tunnel established with transfer statistics*

### Troubleshooting Lessons Learned

During setup, I encountered and solved several real issues:

1. **Permission denied accessing `/etc/wireguard/`**
   - Solution: Used `sudo su` to elevate to root

2. **"Key is not the correct length or format"**
   - Cause: Stray quote characters when typing keys manually
   - Solution: Used `cat > file << 'EOF'` heredoc to paste cleanly

3. **"Configuration parsing error"**
   - Cause: Same as above — extra character at end of key
   - Solution: Carefully verified each key character by character

4. **"client.conf is world accessible" warning**
   - Cause: Default file creation permissions
   - Solution: `chmod 600 client.conf`

5. **"RTNETLINK answers: File exists"**
   - Cause: Client's `AllowedIPs = 10.0.0.0/24` conflicted with server's existing route
   - Solution: Changed client's AllowedIPs to `10.0.0.1/32` (specific server IP only)

6. **"Temporary failure in name resolution: localhost:51820"**
   - Cause: DNS resolution issue with the word `localhost`
   - Solution: Changed Endpoint to `127.0.0.1:51820` (direct IP)

7. **"resolvconf: command not found"**
   - Cause: Missing resolvconf package
   - Solution: Removed `DNS = 8.8.8.8` line from client config (not needed for local test)

---

## 05 - IP Forwarding & NAT

### The Problem

Without IP forwarding and NAT, the client can only talk to the server itself. It cannot reach the wider internet because:

1. **Server drops packets** that aren't destined for itself (by default)
2. **Private IPs (10.0.0.0/24) aren't routable** on the public internet
3. **Responses can't find their way back** to the private client IP

### Solution Part 1: Enable IP Forwarding

Tells the Linux kernel: "Allow this machine to forward packets between interfaces."

```bash
# Enable temporarily
sudo sysctl -w net.ipv4.ip_forward=1

# Verify
cat /proc/sys/net/ipv4/ip_forward
```

Output: `1` means enabled.

![IP Forwarding Enabled](images/IP_FORWARDING.PNG)
*Output of `1` confirms IP forwarding is active — kernel will now forward packets between interfaces*

To make it permanent (survives reboot):
```bash
echo "net.ipv4.ip_forward=1" | sudo tee -a /etc/sysctl.conf
sudo sysctl -p
```

### Solution Part 2: Configure NAT with iptables

```bash
sudo iptables -t nat -A POSTROUTING -o enp0s3 -j MASQUERADE
```

**Command Breakdown:**

| Part | Meaning |
|------|---------|
| `sudo` | Run as root |
| `iptables` | Firewall and packet manipulation tool |
| `-t nat` | Use the NAT table (Network Address Translation rules) |
| `-A POSTROUTING` | Append a rule to apply AFTER routing decision |
| `-o enp0s3` | For packets going OUT on the `enp0s3` interface |
| `-j MASQUERADE` | Rewrite source IP to look like it's from this machine |

### How NAT Solves the Routing Problem

```
WITHOUT NAT:
  Client (10.0.0.2) → Server → Google
  Google sees: "Request from 10.0.0.2"
  Google responds to 10.0.0.2
  → Internet can't route private IPs → Response lost ❌

WITH NAT (MASQUERADE):
  Client (10.0.0.2) → Server (intercepts)
  Server rewrites: "Now I'm 10.0.2.15" (server's real IP)
  Google sees: "Request from 10.0.2.15"
  Google responds to 10.0.2.15 (server)
  Server's connection tracking: "This is for 10.0.0.2 originally"
  Server rewrites back and forwards
  → Client receives response ✅
```

Verify the rule was added:
```bash
sudo iptables -t nat -L POSTROUTING -v
```

![NAT MASQUERADE Rule Applied](images/NAT_IPTABLES.PNG)
*MASQUERADE NAT rule successfully added to POSTROUTING chain on enp0s3 interface*

---

## 06 - Testing & Verification

### Test 1: Tunnel Handshake

```bash
sudo wg show all
```

Verified that both `wg0` (server) and `client` interfaces show:
- Public keys match
- Endpoints connected
- Transfer counters incrementing (proof of data flow)
- Persistent keepalive working

*See "Both Interfaces Connected" screenshot above in WireGuard Configuration section.*

### Test 2: Direct Tunnel Ping

```bash
ping -c 3 10.0.0.1
```

Result: **3 packets transmitted, 3 received, 0% packet loss**

This proves the encrypted tunnel between client (10.0.0.2) and server (10.0.0.1) works.

![Ping Through Tunnel](images/PING_TUNNEL_PROOF.PNG)
*Internal ping to server (10.0.0.1) through encrypted tunnel — 0% packet loss confirms tunnel is fully functional*

### Test 3: HTTP Traffic Through Tunnel

Started a Python HTTP server on the server side:
```bash
cd ~/vpn-project
python3 -m http.server 8000 > /dev/null 2>&1 &
```

Then made an HTTP request through the tunnel:
```bash
curl http://10.0.0.1:8000
```

Result: Received full HTML directory listing from the server, proving HTTP traffic flows through the encrypted tunnel correctly.

```html
<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01//EN" "http://www.w3.org/TR/html4/strict.dtd">
<html>
<head>
<meta http-equiv="Content-Type" content="text/html; charset=utf-8">
<title>Directory listing for /</title>
</head>
<body>
<h1>Directory listing for /</h1>
<hr>
<ul>
<li><a href="keys/">keys/</a></li>
<li><a href="server.conf">server.conf</a></li>
<li><a href="server.conf.backup">server.conf.backup</a></li>
</ul>
</body>
</html>
```

![HTTP Traffic Through Tunnel](images/CURL.PNG)
*HTTP GET request to server through encrypted tunnel returns full HTML response — proving application-layer traffic works correctly*

### Test 4: Internet Access Through Tunnel (THE BIG ONE)

After enabling IP forwarding and adding NAT rules:

```bash
ping -c 3 8.8.8.8
```

Result:
```
PING 8.8.8.8 (8.8.8.8) 56(84) bytes of data.
64 bytes from 8.8.8.8: icmp_seq=1 ttl=64 time=64.1 ms
64 bytes from 8.8.8.8: icmp_seq=2 ttl=64 time=54.4 ms
64 bytes from 8.8.8.8: icmp_seq=3 ttl=64 time=74.4 ms

--- 8.8.8.8 ping statistics ---
3 packets transmitted, 3 received, 0% packet loss
```

**This proves:**
- ✅ IP Forwarding works (server forwards client traffic)
- ✅ NAT/MASQUERADE works (responses route back correctly)
- ✅ Encryption works (data is encrypted through tunnel)
- ✅ External internet access through VPN works

![Internet Access Through VPN](images/PINGING_INTERNET_VIA_VPN.PNG)
*Successfully reaching Google DNS (8.8.8.8) through the VPN tunnel — 0% packet loss confirms full end-to-end functionality including IP forwarding and NAT*

### Summary of Tests

| Test | Goal | Result |
|------|------|--------|
| Handshake | Verify tunnel established | ✅ Both peers connected |
| Internal Ping | Test tunnel between client/server | ✅ 0% packet loss |
| HTTP Traffic | Test application-layer through tunnel | ✅ HTML received |
| External Ping | Test internet through VPN | ✅ 0% packet loss to 8.8.8.8 |

---

## Production Deployment ✅ COMPLETE

This VPN has been deployed to a real, hardened cloud server — it is no longer just a local showcase. It now runs on a **DigitalOcean droplet in Singapore**, carrying all client traffic through a full encrypted tunnel, with DNS, WebRTC, and IPv6 leaks **verified closed by test**.

The production phase covered:
- Droplet provisioning (Ubuntu 22.04 LTS, SGP1)
- Server hardening — key-only SSH, root login disabled, custom SSH port, UFW firewall, non-root sudo user, automatic security updates
- Production WireGuard configuration (full tunnel, reboot-persistent NAT on `eth0`)
- Windows client setup with kill-switch and DNS-leak protection
- Verification: IP change, DNS leak, WebRTC, and IPv6 leak tests — all passing, with proof screenshots

➡️ **Full production write-up: [docs/PRODUCTION_DEPLOYMENT.md](docs/PRODUCTION_DEPLOYMENT.md)**

---

### Future Improvements

- [ ] Add multiple client support
- [ ] Implement automated key rotation
- [ ] Add monitoring with Prometheus + Grafana
- [ ] Configure custom DNS (Pi-hole or AdGuard for ad blocking)
- [ ] Document deployment with infrastructure-as-code (Terraform)

---

## Files in This Repository

```
personal-vpn-build/
├── README.md                           (This file)
├── docs/
│   └── PRODUCTION_DEPLOYMENT.md        (Production deployment on DigitalOcean)
├── configs/
│   ├── server.conf.example             (Sanitized server config template)
│   └── client.conf.example             (Sanitized client config template)
├── images/
│   ├── KEYS_AND_PERMISSIONS.PNG        (Generated keys with chmod 600)
│   ├── WG0_NANO_BLURRED.png            (Server config in nano)
│   ├── CLIENT_NANO_BLURRED.png         (Client config in nano)
│   ├── VPN_UP.PNG                      (WireGuard server started)
│   ├── SERVER_UP_SHOW_ALL.PNG          (Server interface status)
│   ├── CLIENT_UP_SHOW_ALL.PNG          (Both interfaces connected)
│   ├── PING_TUNNEL_PROOF.PNG           (Ping through tunnel - 0% loss)
│   ├── CURL.PNG                        (HTTP test through tunnel)
│   ├── IP_FORWARDING.PNG               (IP forwarding enabled)
│   ├── NAT_IPTABLES.PNG                (NAT MASQUERADE rule)
│   └── PINGING_INTERNET_VIA_VPN.PNG    (Internet through VPN ⭐)
└── .gitignore                           (Excludes actual keys/configs)
```

---

## Why This Project Matters

This wasn't about installing a pre-built VPN. It was about understanding every layer — from how packets flow through routing tables, to how elliptic curve cryptography generates session keys, to why iptables MASQUERADE is essential for NAT to work with private IPs.

The result is a working VPN and a deep understanding of networking and security fundamentals that I can apply to:
- Infrastructure and DevOps
- Security engineering
- Backend systems development
- Cloud architecture

Every command in this repository was executed and verified. Every concept was learned by hitting errors, debugging them, and understanding why they happened.

---

## Acknowledgments

Built as a self-directed learning project during my 4th semester of BSCS at the University of Management & Technology (UMT), Lahore.

---

## Author

**Muhammad Taha Rashid**
- LinkedIn: [linkedin.com/in/muhammad-taha-rashid-408416283](https://linkedin.com/in/muhammad-taha-rashid-408416283)
- GitHub: [github.com/MTahaR-dev](https://github.com/MTahaR-dev)
- Currently: 4th Semester BSCS @ UMT, Lahore | AI/ML & Systems

---

*This documentation is part of a larger journey building deep technical fundamentals before moving into AI/ML engineering and Cyber-Space*