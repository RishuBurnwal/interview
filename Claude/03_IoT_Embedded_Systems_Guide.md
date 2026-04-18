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
