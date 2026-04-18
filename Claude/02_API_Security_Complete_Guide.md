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
