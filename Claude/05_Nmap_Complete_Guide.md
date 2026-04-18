# 🟢 05 — NMAP: Complete Interview Preparation Guide
> **Rishu Kumar | Junior IoT Security Analyst Interview Prep | Round 2**

---

## 📌 NMAP KYA HOTA HAI?

**Nmap = Network Mapper** — ye ek open-source network discovery aur security auditing tool hai. Isse tum:
- Network pe kaunse devices hain pata kar sakte ho
- Kaunse ports open hain dekh sakte ho
- Kaunsi services run ho rahi hain identify kar sakte ho
- OS detect kar sakte ho
- Vulnerabilities scan kar sakte ho

### Real-Life Example 🌍
Soch tum ek naye ghar mein gaye aur check karna hai — kitne kamre hain, kaunse darwaze khule hain, andar kaun hai. Nmap exactly yehi karta hai — network pe ek "survey" karta hai.

---

## 🏗️ NMAP KAISE KAAM KARTA HAI?

Nmap alag-alag tarike ke **probes** (packets) bhejta hai aur responses ke basis pe information gather karta hai.

```
Nmap → [Packets bhejo] → Target Network/Host
Nmap ← [Responses analyse karo] ← Target
Nmap → [Report generate karo]
```

---

## 🔧 IMPORTANT NMAP SWITCHES (Commands)

### Basic Scans:

| Command | Kya Karta Hai |
|---------|---------------|
| `nmap 192.168.1.1` | Basic scan — top 1000 ports |
| `nmap 192.168.1.0/24` | Pura subnet scan |
| `nmap -iL targets.txt` | File se targets load karo |
| `nmap scanme.nmap.org` | Domain scan |

---

### 🎯 PORT SPECIFICATION:

```bash
nmap -p 80 192.168.1.1          # Sirf port 80
nmap -p 80,443,22 192.168.1.1   # Specific ports
nmap -p 1-1000 192.168.1.1      # Port range
nmap -p- 192.168.1.1            # Sabhi 65535 ports
nmap --top-ports 100 192.168.1.1 # Top 100 common ports
```

---

### 🔍 SCAN TYPES — Most Important!

#### 1. TCP SYN Scan (`-sS`) — Default & Stealthy
```bash
nmap -sS 192.168.1.1
```
- "Half-open" scan — SYN bhejo, SYN-ACK milne pe RST bhejo (connection complete nahi)
- **Stealth:** Logs mein kam chance appear hone ke (connection never completed)
- Requires root privileges

**Kaise kaam karta hai:**
```
Nmap → SYN →        Target
Nmap ← SYN-ACK ←   Target (Port Open!)
Nmap → RST →        Target (Connection abort)
// Log mein complete connection nahi gaya!
```

#### 2. TCP Connect Scan (`-sT`) — Full Connection
```bash
nmap -sT 192.168.1.1
```
- Full 3-way handshake complete karta hai
- Logs mein appear hota hai
- Root privilege ki zaroorat nahi

#### 3. UDP Scan (`-sU`) — UDP Ports
```bash
nmap -sU 192.168.1.1
```
- UDP services (DNS-53, SNMP-161, DHCP-67/68) dhundhna
- Slow hota hai

#### 4. NULL Scan (`-sN`) — Completely Stealthy
```bash
nmap -sN 192.168.1.1
```
- Koi flags nahi bhejta — blank packet
- Firewalls bypass possible (ye response hi nahi deta toh?)

#### 5. FIN Scan (`-sF`) — FIN flag only
```bash
nmap -sF 192.168.1.1
```
- Sirf FIN flag bhejta hai
- Open ports se koi response nahi aata

#### 6. XMAS Scan (`-sX`) — Multiple Flags
```bash
nmap -sX 192.168.1.1
```
- FIN + PSH + URG flags — "Christmas tree" like packet
- Same as NULL/FIN — firewall evasion

---

### 🖥️ OS DETECTION & VERSION:

```bash
nmap -O 192.168.1.1          # OS detect karo
nmap -sV 192.168.1.1         # Service version detect karo
nmap -A 192.168.1.1          # Aggressive — OS + Version + Scripts + Traceroute
```

**Example Output:**
```
22/tcp open  ssh     OpenSSH 7.4p1 Debian
80/tcp open  http    Apache httpd 2.4.25
443/tcp open ssl/http Apache httpd 2.4.25
OS: Linux 4.15 - 5.6
```

---

### 🔒 SERVER KO BINA INFORM KIYE PING KAISE KARE?

**Ye bahut important question hai!** Normally ping ICMP packets bhejta hai — jo logged ho sakte hain. Bina detect hue kaise scan karo?

#### Method 1: SYN Scan (Half-open)
```bash
sudo nmap -sS 192.168.1.1
```
Connection complete nahi hota → less logs

#### Method 2: ICMP Ping Disable Karo, Only Port Scan
```bash
nmap -Pn 192.168.1.1
```
`-Pn` = No ping — seedha port scan karo bina host discovery ke
(Host offline bhi dikhe toh bhi scan karega)

#### Method 3: Decoy Scan — Asli IP Chhupaao
```bash
nmap -D RND:10 192.168.1.1
nmap -D 192.168.1.5,192.168.1.6,ME 192.168.1.1
```
- **`-D`** = Decoy — fake IPs bhejo saath mein
- Server ko lagega bahut saari jagah se scan ho raha hai — asli attacker kaunsa hai pata nahi!

#### Method 4: Fragment Packets — IDS Evade Karo
```bash
nmap -f 192.168.1.1
```
- Packets ko fragments mein tod ke bhejo — IDS/IPS signature match nahi kar paata

#### Method 5: Slow Timing — Timing-based Detection Evade
```bash
nmap -T0 192.168.1.1   # Paranoid — extremely slow, IDS evade
nmap -T1 192.168.1.1   # Sneaky
nmap -T3 192.168.1.1   # Normal (default)
nmap -T5 192.168.1.1   # Insane — very fast, easily detected
```

#### Method 6: Randomize Hosts — Predictable Pattern Mat Banao
```bash
nmap --randomize-hosts 192.168.1.0/24
```

#### Method 7: Source Port Spoof
```bash
nmap --source-port 53 192.168.1.1
```
DNS port (53) se scan — kuch firewalls DNS traffic allow karte hain!

---

### 📊 OUTPUT FORMATS:

```bash
nmap -oN output.txt     # Normal text
nmap -oX output.xml     # XML format
nmap -oG output.grep    # Grepable format
nmap -oA output         # Sabhi formats ek saath
```

---

### 🧰 NSE — NMAP SCRIPTING ENGINE

**Kya hai?** Nmap ke built-in scripts jo advanced tasks karte hain.

```bash
nmap --script=http-title 192.168.1.1        # HTTP title dhundho
nmap --script=vuln 192.168.1.1              # Vulnerabilities check
nmap --script=smb-vuln-ms17-010 192.168.1.1 # EternalBlue check (WannaCry)
nmap --script=ftp-anon 192.168.1.1          # Anonymous FTP login
nmap --script=banner 192.168.1.1            # Service banners grab
```

---

### 🌐 HOST DISCOVERY:

```bash
nmap -sn 192.168.1.0/24     # Ping scan — only live hosts, no port scan
nmap -PE 192.168.1.1        # ICMP echo ping
nmap -PP 192.168.1.1        # ICMP timestamp ping
nmap -PS80,443 192.168.1.1  # TCP SYN ping on specific ports
```

---

## 📋 PORT STATES IN NMAP

| State | Matlab |
|-------|--------|
| **open** | Port pe service run ho rahi hai |
| **closed** | Port accessible hai lekin koi service nahi |
| **filtered** | Firewall block kar raha hai — response nahi |
| **unfiltered** | Accessible hai lekin open/closed pata nahi |
| **open\|filtered** | Pata nahi — UDP scan mein common |

---

## ❓ EXPECTED INTERVIEW QUESTIONS WITH ANSWERS

**Q1: Nmap kya hai aur kab use karte hain?**
> A: Nmap (Network Mapper) open-source tool hai network discovery aur security auditing ke liye. Use karte hain — network mapping, open ports/services dhundhna, OS detection, vulnerability scanning. Pen testing ka pehla step reconnaissance mein Nmap essential hai.

**Q2: SYN Scan aur TCP Connect Scan mein kya fark hai?**
> A: SYN Scan half-open hai — connection complete nahi karta, less detectable, root privilege chahiye. TCP Connect Scan full 3-way handshake karta hai — logs mein clearly appear hota hai, normal user rights mein kaam karta hai. Stealth testing ke liye SYN Scan prefer karte hain.

**Q3: Server ko bina bataaye scan kaise karte hain?**
> A: Techniques hain — SYN Scan (half-open), `-Pn` flag (no ping), Decoy scan (`-D`), packet fragmentation (`-f`), slow timing (`-T0`/`-T1`), source port spoofing (`--source-port 53`), host randomization.

**Q4: `-Pn` flag kyun use karte hain?**
> A: `-Pn` ping disable kar deta hai. Agar target ICMP ping block karta hai toh normally Nmap "host down" samjhega aur scan skip karega. `-Pn` se seedha port scan hoti hai — host up hai ya nahi check kiye bina.

**Q5: NSE kya hai? Kaunse scripts use kiye hain?**
> A: NSE (Nmap Scripting Engine) Lua language mein written scripts hain jo advanced functionality dete hain. Commonly used: `vuln` (vulnerability check), `smb-vuln-ms17-010` (EternalBlue), `http-title`, `banner`, `ftp-anon`. Meri internship mein `nmap -A` aur `--script=vuln` use kiye the endpoints assess karne ke liye.

**Q6: Nmap output kaise save karte hain?**
> A: `-oN` normal text, `-oX` XML, `-oG` grepable, `-oA` sabhi formats simultaneously. XML prefer karta hoon kyunki doosre tools (Metasploit, etc.) easily import kar sakte hain.

**Q7: Nmap mein `-A` flag kya karta hai?**
> A: `-A` aggressive scan hai — OS detection (`-O`), version detection (`-sV`), script scanning (`-sC`), aur traceroute sab ek saath enable ho jaate hain. Comprehensive information milti hai lekin noisy hai — easily detected.

---
*File 5 of 10 — Nmap Complete ✅*
