# 🔵 06 — NETWORKING + WIRESHARK: Complete Interview Preparation Guide
> **Rishu Kumar | Junior IoT Security Analyst Interview Prep | Round 2**

---

## 📡 NETWORKING FUNDAMENTALS

### IP ADDRESS KYA HOTA HAI?

IP (Internet Protocol) Address ek **unique identifier** hai har device ka network pe — jaise ghar ka address hota hai.

**Two Versions:**
- **IPv4:** 32-bit, dotted decimal: `192.168.1.100` (4.3 billion addresses — almost exhausted!)
- **IPv6:** 128-bit, hex: `2001:0db8:85a3::8a2e:0370:7334` (virtually unlimited)

---

### IP ADDRESS CLASSES (IPv4):

| Class | Range | Default Subnet | Use |
|-------|-------|----------------|-----|
| A | 1.0.0.0 – 126.255.255.255 | /8 (255.0.0.0) | Large networks (governments, ISPs) |
| B | 128.0.0.0 – 191.255.255.255 | /16 (255.255.0.0) | Medium networks |
| C | 192.0.0.0 – 223.255.255.255 | /24 (255.255.255.0) | Small networks (homes, offices) |
| D | 224.0.0.0 – 239.255.255.255 | — | Multicast |
| E | 240.0.0.0 – 255.255.255.255 | — | Research (reserved) |

**Private IP Ranges (RFC 1918):**
```
Class A: 10.0.0.0/8
Class B: 172.16.0.0/12
Class C: 192.168.0.0/16
```
Ye internet pe route nahi hote — sirf internal use ke liye.

**Special IPs:**
- `127.0.0.1` = Localhost (loopback)
- `0.0.0.0` = All interfaces
- `255.255.255.255` = Broadcast

---

### COMMON PORTS & SECURE PORTS

**Ports Kyun Important Hain?**
IP address = Ghar ka address, Port = Ghar ka kamra number. Alag-alag services alag ports pe "sunti" hain.

#### Well-Known Ports (0-1023):
| Port | Service | Secure Version | Secure Port |
|------|---------|----------------|-------------|
| 21 | FTP | FTPS/SFTP | 990/22 |
| 22 | SSH | — (already secure) | — |
| 23 | Telnet | SSH | 22 |
| 25 | SMTP | SMTPS | 465/587 |
| 53 | DNS | DNS over HTTPS (DoH) | 853 |
| 80 | HTTP | HTTPS | 443 |
| 110 | POP3 | POP3S | 995 |
| 143 | IMAP | IMAPS | 993 |
| 389 | LDAP | LDAPS | 636 |
| 443 | HTTPS | — (already secure) | — |
| 3389 | RDP | — | Use VPN |

#### Registered Ports (1024-49151):
| Port | Service |
|------|---------|
| 3306 | MySQL |
| 5432 | PostgreSQL |
| 6379 | Redis |
| 8080 | HTTP Alternate |
| 8443 | HTTPS Alternate |
| 27017 | MongoDB |

**Security Tip:** Dangerous ports jo khule nahi hone chahiye — 23 (Telnet), 21 (FTP unencrypted), 161 (SNMP v1), 137-139 (NetBIOS).

---

## 🏗️ OSI MODEL — 7 LAYERS

**Real-Life Example:** Ek letter bhejte waqt kya hota hai — wahi 7 layers ka kaam hai.

```
Layer 7: Application   ← User ka interaction (Browser, Email client)
Layer 6: Presentation  ← Data format, encryption/decryption (SSL/TLS)
Layer 5: Session       ← Connection establish/maintain/terminate
Layer 4: Transport     ← Reliable delivery (TCP/UDP), Ports
Layer 3: Network       ← IP addressing, Routing
Layer 2: Data Link     ← MAC address, Frames, Switches
Layer 1: Physical      ← Actual cables, signals, bits
```

### Har Layer Ka Use & Exploit:

| Layer | Protocol | Use | Exploit/Attack |
|-------|----------|-----|----------------|
| 7 - Application | HTTP, DNS, FTP | User services | SQLi, XSS, DNS Spoofing |
| 6 - Presentation | SSL/TLS, JPEG | Encryption | SSL Stripping, Weak Cipher |
| 5 - Session | NetBIOS, RPC | Session mgmt | Session Hijacking |
| 4 - Transport | TCP, UDP | Port delivery | Port Scanning, SYN Flood |
| 3 - Network | IP, ICMP, OSPF | Routing | IP Spoofing, MITM |
| 2 - Data Link | Ethernet, ARP | MAC delivery | ARP Spoofing, MAC Flooding |
| 1 - Physical | Cables, Wi-Fi | Transmission | Cable tapping, Signal jamming |

### Kaise Penetrate Karte Hain Har Layer Pe:

**Layer 1 (Physical):** Physical access, cable sniffing, evil twin WiFi AP

**Layer 2 (Data Link):**
- ARP Spoofing — fake ARP replies bhejo, traffic intercept karo
- MAC Flooding — switch CAM table full karo, switch hub mode mein aa jaaye → sab traffic broadcast
- VLAN Hopping — ek VLAN se doosre mein jump

**Layer 3 (Network):**
- IP Spoofing — source IP fake karo
- ICMP attacks (Ping of Death, Smurf Attack)
- Route Injection — BGP hijacking

**Layer 4 (Transport):**
- SYN Flood — half-open connections se server exhaust karo
- Port Scanning (Nmap)
- TCP Session Hijacking

**Layer 7 (Application):**
- SQLi, XSS, CSRF, SSRF
- DNS Spoofing — fake DNS responses
- HTTP attacks (Slowloris, HTTP Flood)

---

## 🔧 NETWORK TROUBLESHOOTING

### Common Tools:

| Tool | Command | Use |
|------|---------|-----|
| ping | `ping 8.8.8.8` | Host alive check |
| traceroute | `traceroute google.com` | Route trace karo |
| nslookup | `nslookup google.com` | DNS lookup |
| dig | `dig google.com` | Advanced DNS |
| netstat | `netstat -tuln` | Active connections |
| ss | `ss -tuln` | Modern netstat |
| ip | `ip addr show` | IP/interfaces |
| ifconfig | `ifconfig eth0` | Interface config |
| arp | `arp -n` | ARP table |
| route | `route -n` | Routing table |
| curl | `curl -I https://site.com` | HTTP headers check |
| nmap | `nmap -sn network` | Network discovery |

### Network Strength Check:
```bash
# Signal strength (WiFi) on Linux
iwconfig wlan0
# Ping with statistics
ping -c 10 8.8.8.8
# Bandwidth test
iperf3 -s  (server side)
iperf3 -c server_ip  (client)
# Packet loss check
mtr google.com
```

---

## 🦈 WIRESHARK — Packet Analyser

### Wireshark Kya Hai?
Wireshark ek **GUI-based packet analyser** hai jo network interface pe traffic capture karke har packet ko detailed mein dikhata hai.

**Kyun Use Karte Hain:**
- Network troubleshooting
- Protocol analysis
- Security analysis (MITM detect karna)
- Malware traffic analysis
- Learning networking

### Wireshark Ka Interface:

```
┌─────────────────────────────────────────────────┐
│  Menu Bar: File, Edit, View, Capture, Analyse   │
├─────────────────────────────────────────────────┤
│  Filter Bar: [ip.addr == 192.168.1.1]    [Apply]│
├─────────────────────────────────────────────────┤
│  Packet List (Top):                             │
│  No. Time  Source       Dest         Protocol   │
│  1   0.00  192.168.1.1  8.8.8.8      DNS        │
├─────────────────────────────────────────────────┤
│  Packet Details (Middle):                       │
│  ▶ Ethernet II                                  │
│  ▶ Internet Protocol                            │
│  ▶ Transmission Control Protocol                │
│  ▶ Hypertext Transfer Protocol                  │
├─────────────────────────────────────────────────┤
│  Packet Bytes (Bottom): Raw hex/ASCII data      │
└─────────────────────────────────────────────────┘
```

### Capture Karna:
1. Interface select karo (eth0, wlan0, etc.)
2. Filter laga sakte ho capture se pehle
3. Start capture
4. Save as `.pcap` file

### IMPORTANT WIRESHARK FILTERS:

#### Display Filters (Capture ke baad):
```
ip.addr == 192.168.1.1          # Specific IP
ip.src == 10.0.0.1              # Source IP
ip.dst == 8.8.8.8               # Destination IP
tcp.port == 80                  # Specific TCP port
udp.port == 53                  # DNS traffic
http                            # Sirf HTTP traffic
https or ssl or tls             # HTTPS/SSL traffic
dns                             # DNS requests
arp                             # ARP packets
icmp                            # Ping traffic
tcp.flags.syn == 1              # SYN packets (port scan detect)
tcp.flags.reset == 1            # TCP resets
http.request.method == "POST"   # HTTP POST requests
http contains "password"        # Password string dhundho
!(ip.addr == 192.168.1.1)       # Exclude specific IP
```

#### Follow Stream:
- Right click packet → "Follow" → "TCP Stream"
- Puri conversation ASCII mein dikhegi — credentials plaintext mein dikh sakti hain!

### Wireshark Se Security Analysis:

#### 1. ARP Spoofing Detect Karna:
```
arp
# Agar ek MAC address multiple IPs se aaye → ARP Spoofing!
```

#### 2. Password Sniffing (HTTP):
```
http contains "password"
http.request.method == "POST"
# Follow TCP Stream → Plaintext credentials!
```

#### 3. Port Scan Detect Karna:
```
tcp.flags.syn == 1 and tcp.flags.ack == 0
# Agar ek source se bahut saari SYN packets → Port Scan!
```

#### 4. DNS Spoofing Detect:
```
dns
# Agar legitimate domain ke liye suspicious IP → DNS Spoofing
```

#### 5. Malware C&C Traffic:
```
# Unusual DNS queries, regular beaconing (same time interval requests)
# Non-standard ports pe connections
```

### Wireshark Settings & Features:

**Coloring Rules:** Alag protocols alag rang se highlight hote hain — customize kar sakte ho.

**Statistics Menu:**
- Protocol Hierarchy — traffic breakdown
- Conversations — IP/Port level conversations
- IO Graphs — bandwidth graph over time
- Follow Stream — readable data

**Expert Information:** Analyse → Expert Information — errors, warnings, notes automatically highlight karta hai

**Capture Filters (BPF syntax — capture se pehle):**
```
host 192.168.1.1               # Specific host
net 192.168.1.0/24             # Network
port 80                        # Port 80 only
not port 22                    # SSH exclude
src host 192.168.1.1           # Only source
```

---

## 🔌 NETWORK DEVICES

### Hub:
- Dumb device — sab traffic sabko broadcast karta hai
- No intelligence — security nightmare
- Wireshark + Hub = Sab ka traffic visible!
- **Obsolete** — modern networks mein use nahi hota

### Switch:
- MAC table maintain karta hai — sirf correct port pe packet bhejta hai
- More secure than hub
- **MAC Flooding attack:** CAM table full karo → switch hub mode mein → sab traffic broadcast!
- **VLAN support** — network segment kar sakte ho

### Router:
- Layer 3 device — IP routing karta hai
- Networks ke beech traffic route karta hai
- NAT karta hai (private IPs → public IP)
- Firewall bhi ho sakta hai (ACLs)

### Hub vs Switch vs Router:
| Feature | Hub | Switch | Router |
|---------|-----|--------|--------|
| Layer | L1 | L2 | L3 |
| Addressing | None | MAC | IP |
| Traffic | Broadcast all | Unicast | Route |
| Security | None | Some | Most |

---

## ❓ EXPECTED INTERVIEW QUESTIONS WITH ANSWERS

**Q1: OSI model ke 7 layers kya hain aur unka kaam?**
> A: Physical (cables/signals), Data Link (MAC, frames), Network (IP, routing), Transport (TCP/UDP, ports), Session (connection management), Presentation (encryption/format), Application (user services — HTTP, DNS). Security testing ke liye — Layer 2 pe ARP spoofing, Layer 3 pe IP spoofing, Layer 4 pe port scanning, Layer 7 pe web attacks.

**Q2: Wireshark aur Tcpdump mein kya fark hai?**
> A: Wireshark GUI-based hai — visual analysis ke liye. Tcpdump command-line hai — servers pe use hota hai jahan GUI nahi hota. Dono `.pcap` format support karte hain — tcpdump se capture karo, Wireshark mein analyse karo.

**Q3: ARP Spoofing kaise kaam karta hai?**
> A: ARP (Address Resolution Protocol) IP ko MAC mein convert karta hai. ARP Spoofing mein attacker fake ARP replies bhejta hai — "Mera MAC 192.168.1.1 ka hai" → Sab traffic attacker ke paas jaata hai (MITM). Detect: Wireshark mein `arp` filter — ek MAC multiple IPs ke liye reply kare.

**Q4: Port kya hota hai aur kyun important hai?**
> A: Port ek logical endpoint hai network communication ke liye — same IP pe multiple services alag ports pe run karti hain. Port 80 = HTTP, 443 = HTTPS, 22 = SSH. Security ke liye important — unnecessary ports band karo, services isolate karo, firewall rules ports pe apply hoti hain.

**Q5: Network troubleshooting kaise karte hain?**
> A: Pehle connectivity check: `ping` → `traceroute` (route issue?) → `nslookup/dig` (DNS issue?) → `netstat/ss` (listening services?) → Wireshark (packet level analysis). Methodology: Physical → Link → Network → Transport → Application layer mein check karo.

**Q6: TCP aur UDP mein kya fark hai?**
> A: TCP connection-oriented hai — 3-way handshake, reliable delivery, error checking, ordering. UDP connectionless hai — faster, no guarantee, used for DNS, video streaming, VoIP. Security: TCP SYN flood attack possible, UDP amplification DDoS possible.

**Q7: Wireshark mein password kaise dhundhte hain?**
> A: HTTP pe `http contains "password"` ya `http.request.method == "POST"` filter karo, phir Follow TCP Stream. FTP ke liye `ftp` filter — credentials plaintext. TELNET ke liye `telnet` filter. HTTPS/SSH encrypted hai → directly nahi dekh sakte (MITM/SSL stripping needed for HTTPS).

---
*File 6 of 10 — Networking + Wireshark Complete ✅*
