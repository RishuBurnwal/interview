# ⚡ 09 — QUICK REFERENCE CHEAT SHEET
> **Rishu Kumar | Last-Minute Revision | Junior IoT Security Analyst**

---

## 🔴 BURP SUITE — QUICK REFERENCE

```
PROXY → Browser se traffic intercept karo (127.0.0.1:8080)
INTRUDER → Automated attacks:
  ├─ Sniper      : 1 position, multiple payloads (password brute force)
  ├─ Battering   : Multiple positions, SAME payload
  ├─ Pitchfork   : Multiple positions, parallel lists (credential stuffing)
  └─ Cluster Bomb: Multiple positions, ALL combinations (max coverage)
REPEATER → Manual, ek-ek request modify karo
DECODER → Base64/URL/Hex encode-decode
SSL Intercept → Burp CA certificate install karo browser mein → MITM
```

---

## 🟠 API SECURITY — QUICK REFERENCE

```
OWASP API Top 10:
  API1: BOLA/IDOR — object ID badal ke doosra user ka data
  API2: Broken Auth — weak tokens, no rate limiting
  API3: BOPLA — mass assignment (role: admin add karna)
  API4: Resource Consumption — no rate limiting
  API5: Function Level Auth — /admin/* accessible by anyone
  API6: Business Logic — coupon unlimited use
  API7: SSRF — server se internal URLs fetch karwao
  API8: Misconfiguration — CORS *, verbose errors
  API9: Old API versions still running
  API10: Unsafe third-party API consumption

HTTP Methods: GET=read, POST=create, PUT=full update, PATCH=partial, DELETE=delete
Status: 200=OK, 401=Unauth, 403=Forbidden, 404=Not Found, 500=Server Error
JWT: Header.Payload.Signature — Payload visible to all! Don't store secrets in it
```

---

## 🟡 IoT / EMBEDDED — QUICK REFERENCE

```
MCU Types:  Arduino Uno(2KB RAM, 32KB Flash), ESP32(520KB, 4MB, WiFi+BT),
            Raspberry Pi 4(1-8GB RAM, SD card)

Memory:
  RAM  = Volatile, fast, runtime variables
  Flash = Non-volatile, firmware storage (erase in blocks)
  EEPROM = Non-volatile, byte-level erase, config storage
  ROM  = Fixed from factory, bootloader

Secure Boot Process:
  Power ON → ROM Bootloader → Verify Signature → Load Firmware → Verify → Boot
  Signature = SHA256(firmware) encrypted with Manufacturer Private Key
  Verify = Decrypt with Public Key (embedded in device) → Compare hash

IoT OWASP I1-I10:
  I1=Hardcoded passwords, I2=Insecure network services, I4=No secure update,
  I9=Insecure defaults, I10=No physical hardening (UART/JTAG exposed)

Debug Interfaces: UART(serial console), JTAG(debug/flash), SPI/I2C(chip comms)
```

---

## 🔴 INJECTIONS — QUICK REFERENCE

```
SQLi:
  Basic:    ' OR '1'='1  -- (auth bypass)
  Union:    ' UNION SELECT username,password FROM admin --
  Blind:    ' AND SLEEP(5) -- (time-based)
  Fix:      Parameterized queries / prepared statements

Command Injection:
  Attack:   ; cat /etc/passwd  |  ls  && whoami
  Fix:      Never execute OS commands from user input

XSS Types:
  Stored  = Database mein save, har user pe attack
  Reflected = URL mein, phishing
  DOM-based = Client-side JS vulnerable
  Fix: Output encoding, CSP headers, HttpOnly cookies

Path Traversal: ../../../etc/passwd → Fix: canonicalize path, allowlist
XXE: <!ENTITY xxe SYSTEM "file:///etc/passwd"> → Fix: disable external entities
SSTI: {{7*7}} → RCE possible → Fix: don't render user input in templates
```

---

## 🟢 NMAP — QUICK REFERENCE

```
SCAN TYPES:
  -sS = SYN Scan (stealth, half-open, root needed)
  -sT = TCP Connect (full connection, no root)
  -sU = UDP scan
  -sN = NULL scan (no flags, evasion)
  -sX = XMAS scan (FIN+PSH+URG)

USEFUL FLAGS:
  -p-    = All 65535 ports
  -p 80,443 = Specific ports
  -O     = OS detection
  -sV    = Service version
  -A     = Aggressive (OS+Version+Scripts+Traceroute)
  -Pn    = No ping (bypass ICMP block)
  -T0-5  = Timing (T0=slowest/stealth, T5=fastest/noisy)
  -D RND:10 = Decoy (fake IPs)
  -f     = Fragment packets (IDS evade)
  --source-port 53 = DNS port spoof
  -oN/-oX/-oA = Output formats

PORT STATES: open, closed, filtered, open|filtered

NSE Scripts:
  --script=vuln = vulnerability scan
  --script=smb-vuln-ms17-010 = EternalBlue
  --script=banner = service banners
```

---

## 🔵 NETWORKING — QUICK REFERENCE

```
OSI MODEL (Top→Bottom):
  L7 Application  → HTTP, DNS, FTP        → SQLi, XSS, DNS Spoof
  L6 Presentation → SSL/TLS               → SSL Strip, Weak cipher
  L5 Session      → NetBIOS               → Session hijack
  L4 Transport    → TCP/UDP, Ports        → Port scan, SYN flood
  L3 Network      → IP, ICMP              → IP spoof, MITM
  L2 Data Link    → Ethernet, ARP, MAC    → ARP spoof, MAC flood
  L1 Physical     → Cables, WiFi          → Physical tap, Evil twin

IP CLASSES:
  A: 1-126.x.x.x   (255.0.0.0)
  B: 128-191.x.x.x (255.255.0.0)
  C: 192-223.x.x.x (255.255.255.0)
  Private: 10.x, 172.16-31.x, 192.168.x.x

IMPORTANT PORTS:
  21=FTP(unsafe), 22=SSH, 23=Telnet(unsafe!), 25=SMTP, 53=DNS
  80=HTTP, 110=POP3, 143=IMAP, 443=HTTPS, 3306=MySQL, 3389=RDP

DEVICES:
  Hub    = L1, broadcast all (security risk!)
  Switch = L2, MAC-based unicast
  Router = L3, IP routing, NAT

ARP SPOOF DETECT: Wireshark → arp filter → same MAC multiple IPs = Spoofing!
```

---

## 🦈 WIRESHARK — QUICK REFERENCE FILTERS

```
DISPLAY FILTERS:
  ip.addr == 192.168.1.1         # Specific host
  tcp.port == 80                 # Port 80
  http                           # HTTP only
  http.request.method == "POST"  # POST requests
  http contains "password"       # Find passwords
  dns                            # DNS traffic
  arp                            # ARP packets
  tcp.flags.syn==1 && tcp.flags.ack==0  # SYN scan detect
  !(ip.addr == 192.168.1.1)      # Exclude host

USEFUL ACTIONS:
  Follow TCP Stream → readable conversation
  Statistics → Protocol Hierarchy → traffic breakdown
  Analyse → Expert Information → errors/warnings
  Edit → Find Packet → search in data

CAPTURE FILTERS (BPF):
  host 192.168.1.1
  port 80
  not port 22
  net 192.168.1.0/24
```

---

## 🔐 CRYPTOGRAPHY — QUICK REFERENCE

```
HASHING:
  MD5=broken, SHA-1=weak, SHA-256=✅, SHA-512=✅, bcrypt=✅ (passwords)
  Properties: One-way, Deterministic, Fixed size, Avalanche effect
  Salt → Defeats rainbow table attacks

SYMMETRIC (Same key):
  DES=broken, AES-128=✅, AES-256=military grade
  Use: Bulk data encryption (fast)
  Problem: Key distribution

ASYMMETRIC (Public-Private keypair):
  RSA, ECC (IoT preferred — smaller keys)
  Public key = encrypt, Private key = decrypt
  Use: Key exchange, digital signatures, SSL

HTTPS FLOW:
  1. TLS Handshake → Server sends public key certificate
  2. Client verifies CA signature
  3. Client encrypts AES session key with server's public key
  4. Both share session key → AES symmetric encryption starts

DIGITAL SIGNATURE:
  Sign:   hash(document) → encrypt with PRIVATE KEY
  Verify: decrypt with PUBLIC KEY → compare with hash(document)
  Use in Secure Boot: Firmware authenticity verification

PKI: CA → Issues certificates → Maps identity to public key
IoT PKI: USB tokens, smart cards, crypto tokens
```

---

## 🔒 SECURITY STANDARDS — QUICK REFERENCE

```
OWASP TOP 10 (Web 2021):
  A01: Broken Access Control
  A02: Cryptographic Failures
  A03: Injection (SQLi, XSS, Command Injection)
  A04: Insecure Design
  A05: Security Misconfiguration
  A06: Vulnerable Components
  A07: Auth Failures
  A08: Software & Data Integrity (Secure Boot!)
  A09: Logging Failures
  A10: SSRF

CWE IMPORTANT:
  CWE-89  = SQLi
  CWE-79  = XSS
  CWE-78  = Command Injection
  CWE-798 = Hardcoded Credentials
  CWE-200 = Information Exposure
  CWE-287 = Improper Authentication

FRAMEWORKS:
  MITRE ATT&CK = Attack techniques matrix
  CVE = Specific vulnerability identifier
  CVSS = Severity scoring (0-10): Critical=9-10, High=7-9, Med=4-7, Low=0-4
```

---

## 📋 INDIA CYBER LAWS — QUICK REFERENCE

```
IT Act 2000 Key Sections:
  Sec 43  = Unauthorized access (civil)
  Sec 66  = Computer offense criminal (3 years)
  Sec 66C = Identity theft (3 years)
  Sec 66E = Privacy violation — intimate images
  Sec 66F = Cyber terrorism (LIFE IMPRISONMENT)
  Sec 70  = Critical infrastructure attack (10 years)

CERT-In: National cybersecurity agency — report incidents here
Mandatory: 6-hour incident reporting rule (2022)
GDPR: EU law — 72-hour breach notification, up to 4% revenue fine
CFAA: USA — unauthorized computer access federal crime
```

---

## 🛡️ NETWORK SECURITY DEVICES — QUICK REFERENCE

```
FIREWALL TYPES:
  Packet Filter = L3/L4, IP/Port based, stateless
  Stateful      = Connection tracking
  WAF           = L7, HTTP inspection, SQLi/XSS detect
  NGFW          = All-in-one, DPI, IPS integrated

IDS vs IPS:
  IDS = Detect only, out-of-band (passive)
  IPS = Detect + Block, inline (active)
  Detection: Signature-based (known) vs Anomaly-based (behavior)

WiFi Security:
  WEP=❌broken, WPA=❌weak, WPA2=✅(KRACK vulnerable), WPA3=✅✅best
  Attacks: Evil Twin, Deauth, WPA2 handshake capture+offline crack, PMKID

DMZ = Isolation zone for public servers (web, mail, DNS)
  Internet → External FW → [DMZ: Web Server] → Internal FW → Internal Network

VPN = Encrypted tunnel, protects client
Reverse Proxy = Protects server (nginx, Cloudflare)
```

---

## 🎯 INTERVIEW DAY CHECKLIST

- [ ] Resume ki copy print ki ya phone mein hai?
- [ ] Burp Suite ke 4 Intruder types yaad hain?
- [ ] OWASP Web + API + IoT Top 10 yaad hain?
- [ ] Secure Boot process step-by-step explain kar sakte ho?
- [ ] Nmap stealth techniques yaad hain?
- [ ] Apne 3 projects confidently explain kar sakte ho?
- [ ] IT Act Sections 66, 66F, 70 yaad hain?
- [ ] CWE numbers yaad hain (SQLi=89, XSS=79)?
- [ ] Cryptography — symmetric vs asymmetric clear hai?
- [ ] HTTPS handshake step-by-step explain kar sakte ho?

---

## 💡 LAST-MINUTE POWER LINES

> *"Burp Suite essentially ek controlled MITM attack hai — HTTPS decrypt karne ke liye apna CA certificate browser mein install karte hain."*

> *"Secure Boot manufacturer ki private key se signed firmware verify karta hai — tampered firmware ki signature match nahi karti, device boot nahi hota."*

> *"SQL Injection mein user data interpreter ke paas command ban jaata hai — fix: parameterized queries mein data aur query alag-alag treat hote hain."*

> *"Nmap -sS half-open scan hai — connection complete nahi karta isliye logs mein appear hone ke chances kam hote hain."*

> *"Pen tester aur attacker mein ek hi fark hota hai — written authorization."*

---
*File 9 of 9 — Quick Reference Cheat Sheet ✅*
*All files ready for: 01-BurpSuite, 02-API, 03-IoT, 04-Injections, 05-Nmap, 06-Networking+Wireshark, 07-Threading+CyberLaws+NetworkSecurity, 08-Resume+Crypto, 09-CheatSheet*
