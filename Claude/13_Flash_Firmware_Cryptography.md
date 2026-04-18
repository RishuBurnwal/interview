# 💾 13 — FLASH MEMORY: IMAGE STORAGE, FIRMWARE UPGRADE & CRYPTOGRAPHY DEEP DIVE
> **Rishu Kumar | Junior IoT Security Analyst Interview Prep | Round 2**

---

# PART 1: FLASH MEMORY MEIN IMAGES KAISE SAVE HOTI HAIN?

## 📷 IMAGE STORAGE — COMPLETE FLOW

### Raw Image Data Kya Hota Hai?

Ek digital image asliyat mein **pixels ka grid** hoti hai. Har pixel = RGB values:

```
Red   = 8 bits (0-255)
Green = 8 bits (0-255)
Blue  = 8 bits (0-255)
Total = 24 bits per pixel = 3 bytes

1080p image (1920×1080):
= 1920 × 1080 × 3 bytes
= 6,220,800 bytes
≈ 6 MB (raw, uncompressed!)
```

### Compression Kyun Zaroori Hai?

Flash memory limited hoti hai (IoT mein megabytes mein) — 6MB per image affordable nahi.

### Image Formats aur Unka Storage:

| Format | Type | Compression | Best For | Typical Size (1080p) |
|--------|------|-------------|----------|----------------------|
| BMP | Raster | None (raw) | Simple, legacy | ~6 MB |
| JPEG | Raster | Lossy (DCT) | Photos, cameras | ~100-500 KB |
| PNG | Raster | Lossless (Deflate) | Graphics, screenshots | ~1-3 MB |
| WEBP | Raster | Both | Web, modern | ~100-200 KB |
| RAW | Raster | None | DSLR cameras | ~15-25 MB |

---

## 🔬 JPEG COMPRESSION — STEP BY STEP (Flash Mein Kaise Jaata Hai)

```
Step 1: Color Space Convert
  RGB → YCbCr (Y=brightness, Cb/Cr=color)
  Human eye brightness ke liye sensitive hai, color ke liye less
  Cb, Cr channels ko downsample karo → less data

Step 2: 8×8 Blocks Mein Divide
  Image ko 8x8 pixel blocks mein tod do

Step 3: DCT (Discrete Cosine Transform)
  Har 8x8 block ke pixel values → frequency domain
  Result: Low frequencies (large areas of similar color) = large values
          High frequencies (fine details, edges) = small values

Step 4: Quantization (Lossy step!)
  Frequency values ko quality factor se divide karo
  High frequencies → rounded to 0 (details lose hote hain)
  Quality = 100 → less lossy, bigger file
  Quality = 50  → more lossy, smaller file

Step 5: Huffman Encoding (Lossless compression)
  Frequently occurring values → short codes
  Rare values → long codes

Step 6: Result = Compressed JPEG bytes → Flash mein likho
```

### Flash Mein Image File Kaise Store Hoti Hai:

```
Flash Memory Address Map (Example — Camera IoT Device):
┌─────────────────────────────────────┐ 0x00000000
│ Bootloader (read-protected)         │ (32 KB)
├─────────────────────────────────────┤ 0x00008000
│ Firmware (Application code)         │ (512 KB)
├─────────────────────────────────────┤ 0x00088000
│ Configuration (WiFi, settings)      │ (64 KB)
├─────────────────────────────────────┤ 0x00098000
│ Image Storage Area                  │
│ ┌─────────────────────────────────┐ │
│ │ File Table (index of images)    │ │
│ │ [Slot 0: 0x000A0000, 145KB]    │ │
│ │ [Slot 1: 0x000C4400, 233KB]    │ │
│ │ [Slot 2: empty]                 │ │
│ └─────────────────────────────────┘ │
│ Image Data (JPEG bytes)             │ (Remaining space)
└─────────────────────────────────────┘ End of Flash
```

### Flash Write Process:

```
Camera captures image → JPEG compression → 
Write to Flash:

1. Erase Block (MUST before write!)
   flash_erase(address, block_size)
   
2. Write Page by Page (flash writes in pages — 256 bytes to 4KB)
   for (offset = 0; offset < image_size; offset += PAGE_SIZE):
       flash_write(base_addr + offset, data + offset, PAGE_SIZE)
       
3. Verify (read back and compare)
   flash_read(base_addr, verify_buf, image_size)
   memcmp(image_data, verify_buf, image_size)
   
4. Update File Table
   file_table[slot].address = base_addr
   file_table[slot].size = image_size
   file_table[slot].timestamp = current_time
   flash_write(FILE_TABLE_ADDR, &file_table, sizeof(file_table))
```

### Wear Leveling (Flash Lifespan):
```
Flash cells → ~10,000-100,000 erase cycles
Ek jagah baar baar likho → cell deteriorate ho jaayega

Wear Leveling Algorithm:
  Track har block ke erase count
  Always choose least-erased block for new writes
  → Writes evenly distribute ho jaati hain → longer flash life
```

---

# PART 2: FIRMWARE UPGRADE — COMPLETE DEEP DIVE

## 🔄 FIRMWARE KYA HOTA HAI?

**Firmware** = Device ka embedded software — MCU ke Flash mein stored, hardware directly control karta hai.

```
Firmware vs Software vs OS:
  Software: General-purpose programs (Word, Chrome) — OS pe run hota hai
  OS: Hardware abstraction layer (Linux, Windows, Android)
  Firmware: Directly hardware control karta hai — MCU pe bare metal ya RTOS
```

### Firmware Components:
```
Firmware Binary (firmware.bin)
├── Bootloader section
├── Application code (main logic)
├── Libraries (lwIP, mbedTLS, FreeRTOS)
├── Hardware drivers (GPIO, UART, SPI)
├── Configuration data
└── Metadata (version, checksum, signature)
```

---

## 📦 FIRMWARE UPGRADE PROCESS — HOW IT WORKS

### Over-The-Air (OTA) Update Architecture:

```
┌─────────────┐  HTTPS     ┌─────────────────┐
│  IoT Device │ ─────────► │  Update Server  │
│             │ ◄───────── │  (CDN/Cloud)    │
│  ESP32,     │  Encrypted │                 │
│  STM32,     │  Firmware  │  firmware.bin   │
│  RPi        │            │  + signature    │
└─────────────┘            └─────────────────┘
```

### OTA Update Step-by-Step:

```
Device Side:
Step 1: Update Check
  → HTTPS request to server: "Current version: 1.2.3"
  → Server: "New version 1.3.0 available!"
  → Download URL + expected hash/signature

Step 2: Download Firmware
  → HTTPS GET request → firmware.bin download karo
  → Store in SECONDARY/UPDATE partition (not overwrite running code!)

Step 3: Integrity Check (Hash)
  → SHA-256 hash calculate karo downloaded firmware ka
  → Compare with server-provided hash
  → Mismatch? → Abort! (corrupted download)

Step 4: Authenticity Check (Signature Verify)
  → Signature = RSA/ECDSA encrypted hash (manufacturer's private key)
  → Device ka embedded public key se decrypt karo signature
  → Compare with calculated hash
  → Mismatch? → REJECT! Tampered firmware!

Step 5: Apply Update
  → Reboot karo
  → Bootloader secondary partition se boot karta hai
  → Rollback marker set karo (agar boot fail → rollback to old)

Step 6: Confirmation
  → New firmware successfully boots
  → "Commit" karo → primary partition pe copy
  → Old firmware overwrite
```

---

## 🔐 ENCRYPTED FIRMWARE — ANDAR JAAKE DECRYPT KAISE HOGA?

**Ye bahut important interview question hai!**

### Scenario: Camera/IoT Device Update

**Problem:** Firmware encrypted hai → kaise update hoga?

### Solution Architecture — Secure Firmware Upgrade Framework:

```
MANUFACTURER SIDE:
┌─────────────────────────────────────────────────────────────┐
│                                                             │
│  Raw Firmware (plaintext binary)                           │
│       ↓                                                     │
│  Sign with Manufacturer Private Key (RSA-2048/ECDSA-P256)  │
│       ↓                                                     │
│  Encrypt with AES-256-CBC/GCM                              │
│       ↓                                                     │
│  Package: [Signature || Encrypted Firmware || Metadata]    │
│       ↓                                                     │
│  Publish to Update Server                                   │
└─────────────────────────────────────────────────────────────┘

DEVICE SIDE (Kaise Decrypt Hoga?):
┌─────────────────────────────────────────────────────────────┐
│                                                             │
│  Download Encrypted Package                                 │
│       ↓                                                     │
│  Verify Signature (Manufacturer Public Key — built-in ROM)  │
│       ↓ Valid!                                              │
│  Decrypt with AES Key                                       │
│  (KEY KAHAN SE AAYEGI? → OPTIONS:)                         │
│                                                             │
│  Option A: Pre-shared key (factory mein burn karo)         │
│  Option B: Key Exchange (TLS session se derive)            │
│  Option C: Secure Element (hardware key storage)           │
│  Option D: Device-unique key (derived from UID)            │
│       ↓                                                     │
│  Decrypted Firmware                                         │
│       ↓                                                     │
│  Hash Verify (SHA-256)                                      │
│       ↓                                                     │
│  Flash karo → Reboot                                        │
└─────────────────────────────────────────────────────────────┘
```

### AES Key Management — Options Detailed:

#### Option A: Pre-Shared Key (PSK)
```
Factory mein har device mein same AES key burn karo

Problem: Agar ek device compromise → sabki key exposed!
Better: Unique key per device (Option D)
```

#### Option B: TLS-derived Key
```
Device aur server ke beech TLS session establish karo
TLS session se derived key use karo firmware decrypt karne ke liye
Key = HKDF(TLS_master_secret, "firmware_decryption", device_id)

Advantage: Key never transmitted, derived on-the-fly
```

#### Option C: Secure Element (Best Practice!)
```
ATECC608A ya SE050 chip → hardware key storage
Key kabhi plaintext mein outside chip nahi jaati
Device ek decryption request se se chip ko bhejta hai
Chip internally decrypt karta hai aur result deta hai

Attack resistance: Even if attacker device ka MCU access kare
                   Secure Element ka key read nahi ho sakta
```

#### Option D: Device-Unique Key (Most Common Practical)
```
Har device ka UID hota hai (silicon-level unique)
Key = HKDF(device_UID || device_certificate || "firmware_key")

Server: device-specific firmware encrypt karta hai (or per-batch)
Device: apna unique key derive karta hai → decrypt
```

---

## 🔒 DUAL BANK FLASH ARCHITECTURE (Safe Updates):

```
┌─────────────────────────────────────┐
│ BANK A (Active — currently running) │ ← CPU currently here se run kar raha hai
│ firmware v1.2.3                     │
├─────────────────────────────────────┤
│ BANK B (Update target — empty)      │ ← Naya firmware yahan download hoga
│ (empty / old backup)                │
└─────────────────────────────────────┘

Update Process:
1. Download karo → Bank B mein likho
2. Hash + Signature verify karo Bank B ka
3. Bootloader ko batao: "Next boot Bank B se karo"
4. Reboot
5. Bootloader Bank B se boot karta hai
6. Naya firmware OK? → Bank A erase, Bank B copy to Bank A
   Naya firmware fail? → Rollback! Bank A se boot karo (old safe version)
```

### Real Example — ESP32 OTA Update (Arduino/ESP-IDF):
```cpp
// ESP32 OTA example (simplified)
#include <Update.h>
#include <WiFiClientSecure.h>

WiFiClientSecure client;
client.setCACert(ca_cert);          // HTTPS verify
client.connect("update.server.com", 443);

// HTTPS se firmware download
HTTPClient http;
http.begin(client, "https://update.server.com/firmware.bin");
int httpCode = http.GET();

// Signature verify (before applying)
bool signatureValid = verifySignature(firmwareData, signature, PUBLIC_KEY);
if (!signatureValid) {
    Serial.println("SIGNATURE INVALID — Rejecting update!");
    return;
}

// Apply update
Update.begin(contentLength);
Update.write(buffer, len);
if (Update.end()) {
    ESP.restart();  // Reboot to new firmware
}
```

---

## 🛡️ FIRMWARE SECURITY ATTACKS & DEFENSES:

| Attack | Description | Defense |
|--------|-------------|---------|
| Firmware Extraction | UART/JTAG se dump | Secure boot + Read protection |
| Firmware Tampering | Binary modify karo, sign verify bypass | Digital signature mandatory |
| Downgrade Attack | Old vulnerable version flash karo | Version counter (rollback protection) |
| Replay Attack | Old update packet reuse karo | Nonce/timestamp in update |
| MITM in Update | Update traffic intercept | Certificate pinning + HTTPS |
| Fake Update Server | DNS spoof karo | Certificate pinning, HPKP |
| Decryption Key Extraction | Flash se key read karo | Secure element, OTP fuses |

---

# PART 3: CRYPTOGRAPHY + DIGITAL SIGNATURES — DEEP DIVE

## 🔐 ASYMMETRIC CRYPTOGRAPHY IN DEPTH

### RSA — Rivest Shamir Adleman:

```
Math behind RSA:
1. Choose two large primes: p, q
2. n = p × q  (modulus — public)
3. φ(n) = (p-1)(q-1)
4. Choose e: gcd(e, φ(n)) = 1  (public exponent, usually 65537)
5. Calculate d: e × d ≡ 1 (mod φ(n))  (private exponent — secret!)

Public Key: (n, e)
Private Key: (n, d)

Encrypt: C = M^e mod n
Decrypt: M = C^d mod n

Security: Factoring n into p and q is computationally infeasible
          (n = 2048 bits → take millions of years on classical computer)

IoT Issue: RSA computation heavy hai → large key sizes → slow on MCUs
```

### ECC (Elliptic Curve Cryptography) — IoT Preferred:

```
Why ECC for IoT?
  RSA-2048 ≈ ECC-256 security level
  ECC key 4x smaller → less memory, less computation
  Perfect for resource-constrained IoT devices!

Common curves:
  P-256 (secp256r1) — NIST approved, most common
  Curve25519 — Modern, fast, constant-time
  secp256k1 — Bitcoin uses this

ECDSA (Elliptic Curve Digital Signature Algorithm):
  → Firmware signing ke liye use hota hai!
  → TLS certificates mein common
```

### HMAC — Hash-based Message Authentication Code:

```
HMAC = Hash(Key || Message)
     = SHA-256(secret_key || data)

Use cases:
  - API authentication (X-Hub-Signature)
  - JWT signature (HS256 = HMAC-SHA256)
  - MQTT message authentication
  - Firmware integrity within sessions

vs Digital Signature:
  HMAC: Symmetric — same key verify karta hai jo sign karta hai
  Sig:  Asymmetric — private key sign, public key verify (different parties)
```

---

## 📜 DIGITAL CERTIFICATES — X.509 FORMAT

```
X.509 Certificate Structure:
┌────────────────────────────────────────┐
│ Version (v3)                           │
│ Serial Number (unique identifier)      │
│ Signature Algorithm (SHA256withRSA)    │
│ Issuer: CN=DigiCert CA                 │
│ Validity:                              │
│   Not Before: 2024-01-01              │
│   Not After:  2025-01-01              │
│ Subject: CN=example.com               │
│ Public Key Info:                       │
│   Algorithm: RSA-2048                 │
│   Public Key: [2048-bit key]          │
│ Extensions:                            │
│   Subject Alt Names: example.com      │
│   Key Usage: Digital Signature        │
│   Extended Key Usage: TLS             │
│ Signature: [CA's digital signature]   │
└────────────────────────────────────────┘
```

### Certificate Chain:
```
Root CA (self-signed, pre-installed in OS/browser)
   ↓ signs
Intermediate CA
   ↓ signs
End Entity Certificate (example.com)

Browser verification:
  example.com cert → signed by Intermediate CA?
  Intermediate CA → signed by Root CA?
  Root CA → in trusted store? ✅ → VALID!
```

### Certificate Pinning (IoT Important!):
```
Normal TLS: Any trusted CA can issue cert for any domain
Pin:        Device only accepts specific certificate or public key

Advantage: Fake certificate (even from trusted CA) → REJECTED!
           MiTM attacks become impossible

Implementation:
// In firmware — pin the cert or public key hash
const char* PINNED_CERT_HASH = "sha256/AAAAAABBBBBB...";

// During TLS handshake — compare
if (certHash != PINNED_CERT_HASH) {
    reject_connection();
}

Security Testing Bypass:
  Android: Frida + script to hook certificate check
  → ssl_pinning_bypass.js from GitHub
  → run: frida -U -l ssl_pinning_bypass.js -f com.app.name
```

---

## 🔑 KEY MANAGEMENT IN IoT

```
Key Hierarchy:
┌─────────────────────────────────────┐
│ Root Key (Master)                   │
│ → stored in Secure Element/HSM      │
│ → never leaves hardware             │
└─────────────┬───────────────────────┘
              │ derives
┌─────────────▼───────────────────────┐
│ Device Identity Key                 │
│ → unique per device                 │
│ → used for authentication           │
└─────────────┬───────────────────────┘
              │ derives (per session)
┌─────────────▼───────────────────────┐
│ Session Keys                        │
│ → TLS session key                   │
│ → Firmware decryption key           │
│ → Short-lived, rotate frequently    │
└─────────────────────────────────────┘
```

---

## ❓ EXPECTED INTERVIEW QUESTIONS

**Q1: Camera update aata hai, firmware encrypted hai — device mein kaise decrypt hoga?**
> A: Device mein pehle se ek symmetric key hoti hai — ya to factory mein OTP fuses mein burn ki gayi, ya secure element mein stored, ya device ke unique UID se derived. Update download hone ke baad — pehle digital signature verify hoti hai manufacturer ki public key se (ROM mein embedded). Valid hone ke baad AES key se decrypt karte hain. Ye dual-bank flash architecture mein secondary partition mein hota hai — taaki failure pe rollback ho sake.

**Q2: Flash memory mein JPEG image kaise save hoti hai?**
> A: Camera sensor se raw RGB data aata hai → JPEG compression hoti hai (DCT transform, quantization, Huffman encoding) → compressed bytes flash pe write hote hain page-by-page. Write se pehle block erase karna mandatory hai flash mein. File table update hoti hai image ka address, size, timestamp track karne ke liye.

**Q3: RSA aur ECC mein kya fark hai aur IoT ke liye kaunsa better hai?**
> A: ECC same security level 4x smaller key size pe provide karta hai — RSA-2048 ≈ ECC-256. IoT mein limited RAM, CPU, battery hoti hai — ECC ka computation RSA se bahut faster hai constrained devices pe. Isliye IoT firmware signing, TLS certificates mein ECC (P-256 ya Curve25519) prefer kiya jaata hai.

**Q4: Rollback attack kya hai aur kaise defend karte hain?**
> A: Rollback attack mein attacker purani, vulnerable firmware version flash karta hai — new security patches bypass karne ke liye. Defense: Monotonic version counter use karo (hardware counter jo sirf badh sakta hai, ghata nahi) — agar version <= current version, reject karo. ATECC608A aur similar chips hardware monotonic counter provide karte hain.

**Q5: Certificate pinning bypass kaise karte hain (testing mein)?**
> A: Android pe Frida framework use karte hain — ssl_pinning_bypass.js script hook karta hai javax.net.ssl.TrustManager aur OkHttp certificate check functions. Phir aur bhi — Magisk Xposed framework mein TrustMeAlready ya SSLUnpinning module. iOS pe objection framework use hota hai. Hum ye authorized pen testing mein use karte hain to verify certificate pinning properly implemented hai.

---
*File 13 — Flash Memory Image Storage + Firmware Upgrade + Cryptography Complete ✅*
