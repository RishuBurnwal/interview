# ⚡ 15 — UPDATED QUICK REFERENCE: NEW TOPICS CHEAT SHEET
> **Rishu Kumar | New Topics Revision | Junior IoT Security Analyst**

---

## 📷 CV / COMPUTER VISION IN IoT
```
CV = Images/video se real-world info extract karna
Pipeline: Capture → Preprocess → Feature Extract → Model → Output
IoT Use: Smart doorbell (face detect), factory robots, security cameras

Security Risks:
  Adversarial attack = invisible noise → model wrong classify kare
  Unencrypted RTSP stream = camera feed hijack
  RTSP attack: vlc rtsp://admin:admin@192.168.1.1:554/
```

---

## ⚡ ELECTRONICS BASICS
```
CAPACITOR = Charge store karta hai (temporary)
  Electrolytic = Polarized, 1μF-10000μF, power supply
  Ceramic = Non-polarized, 1pF-100nF, signal filter

VOLTAGE REGULATOR:
  7805 = 5V output, Arduino
  7833 = 3.3V output, ESP32/ESP8266
  LDO = Low dropout, battery-powered IoT

IC PACKAGES:
  DIP = Breadboard friendly, pins visible (easy to probe = security risk)
  BGA = Pins underneath, tamper resistant
  QFP = Pins on 4 sides, moderate

IC TYPES:
  ATECC608A = Crypto co-processor (secure key storage)
  TPM 2.0 = Trusted Platform Module
  NXP SE050 = Secure element for IoT PKI
```

---

## 🔧 MULTIMETER — IoT SECURITY
```
MODES:
  DC Voltage (V⎓) = Battery/power check
  Continuity (🔊) = Circuit complete? Beep = YES
  Resistance (Ω) = Component value

IoT Security Use:
  UART Pin ID:
    GND  = 0V constant
    VCC  = 3.3V or 5V constant
    TX   = Fluctuates during boot (data transmit)
    RX   = Usually high (3.3V) idle

  Then: USB-to-UART adapter → minicom -s → /dev/ttyUSB0 → 115200 baud
  → Serial console → Root shell possible!
```

---

## 🌡️ SENSORS vs ACTUATORS
```
SENSOR  = Physical → Electrical (INPUT)
  Temperature: DHT22, LM35, DS18B20
  Motion: HC-SR501 (PIR)
  Distance: HC-SR04 (Ultrasonic)
  Gas: MQ-2(smoke), MQ-7(CO)
  Light: LDR, BH1750

ACTUATOR = Electrical → Physical (OUTPUT)
  Motor: DC Motor, Servo (SG90), Stepper
  Switch: Relay (control 230V AC from 5V MCU!)
  Output: LED, Buzzer, LCD, Speaker

RELAY SECURITY: Relay control line compromise → appliance always ON/OFF
```

---

## 📡 IoT COMMUNICATION — QUICK REFERENCE
```
PROTOCOL   RANGE    POWER    USE              MAIN ATTACK
WiFi       100m     High     Smart home       Evil Twin, WPA2 crack
BLE        100m     V.Low    Wearables        BlueSnarfing, BIAS
Zigbee     100m     V.Low    Smart bulbs      Network key sniff
Z-Wave     100m     Low      Premium home     S2 attack surface limited
MQTT (TCP) Network  N/A      All IoT          Subscribe #, port 1883 sniff
LoRa       15km     V.Low    Smart city       Replay, gateway compromise
RFID LF    1m       Passive  Access cards     125kHz = easily clonable!
NFC        10cm     Passive  Contactless pay  Relay attack

MQTT Attack:
  mosquitto_sub -h target -t "#" -v    → ALL topics!
  mosquitto_pub -h target -t "home/ac" -m "OFF"   → Actuator control!

RTSP Attack:
  cameradar -t 192.168.1.0/24         → Find cameras
  vlc rtsp://admin:admin@cam_ip/live  → View stream
```

---

## 🏗️ IoT ARCHITECTURE — 5 LAYERS
```
L5 Business:    Analytics, profit models
L4 Application: App dashboard, mobile app
L3 Middleware:  MQTT broker, cloud (AWS IoT)
L2 Network:     WiFi, Zigbee, BLE, LoRa
L1 Perception:  Sensors, Actuators, MCU, Firmware

Each layer attacks:
  L1 = UART/JTAG, physical tamper, voltage glitch
  L2 = Traffic sniff, protocol attacks (MQTT subscribe all)
  L3 = API attacks, unauthorized access, broker exploit
  L4 = XSS, SQLi, IDOR, CSRF
  L5 = Data exfiltration, business logic abuse
```

---

## 🔴 IoT HACKING — QUICK FLOW
```
1. Recon: Shodan → "port:23 busybox" / FCC ID search / CVE check
2. Scan:  nmap -sV -p 23,80,443,554,1883,5683 target
3. Exploit:
   a) Default creds → hydra -C defaults.txt http/telnet/ssh
   b) UART → Multimeter → USB-UART → minicom → boot shell
   c) Firmware → binwalk -e → strings → hardcoded passwords
   d) Web UI → Burp Suite → SQLi/XSS/Command Injection
   e) MQTT → mosquitto_sub -t "#" → all data
   f) RTSP → vlc rtsp://admin:admin@cam/live → video feed

Ghidra for firmware binary analysis:
  Import binary → Auto Analyze → Find main() → String references
  Hardcoded: passwords, IP addresses, encryption keys, debug tokens
```

---

## 💾 FLASH MEMORY — QUICK REFERENCE
```
TYPES:
  NAND = Dense, cheap, block erase → Firmware bulk storage
  NOR  = Fast read, execute-in-place → Bootloader

WRITE PROCESS:
  ERASE (block) → WRITE (page by page) → VERIFY
  Wear Leveling = Distribute writes evenly (10k-100k cycle limit)

IMAGE STORAGE:
  Raw image = 1920×1080×3 = ~6MB
  JPEG = DCT → Quantization → Huffman → 100-500KB
  File Table = Address + Size + Timestamp per image slot
```

---

## 🔄 FIRMWARE UPGRADE — SECURITY FLOW
```
ENCRYPTED FIRMWARE DECRYPT:
  Device side mein pre-stored key:
    Option A: Factory burn OTP (PSK)
    Option B: TLS session derived key
    Option C: Secure Element (ATECC608A) ← BEST
    Option D: Device UID derived key

UPDATE SECURITY CHECKS:
  1. HTTPS download (certificate pinning)
  2. SHA-256 hash verify (integrity)
  3. ECDSA signature verify with manufacturer public key (authenticity)
  4. Version > current (rollback protection)
  5. Write to BANK B (dual bank — safe rollback)
  6. Boot test → success? Commit. Fail? Rollback Bank A!

ATTACKS:
  Downgrade attack → version counter prevent karo
  MITM update → certificate pinning
  Fake update server → cert pinning + HPKP
```

---

## 🌐 OSI LAYER PENETRATION TESTING — QUICK REFERENCE
```
L7 Application: SQLi, XSS, DNS poison, HTTP flood, Slowloris
  Tools: Burp, SQLmap, hping3

L6 Presentation: SSL Strip, Weak ciphers (RC4, DES, SSLv3)
  Tools: sslstrip, sslscan, testssl.sh
  Defense: HSTS, TLS 1.3 only

L5 Session: Session fixation, session hijacking (cookie steal)
  Defense: New session ID after login, HttpOnly cookies

L4 Transport: SYN Flood, port scan, UDP amplification
  Tools: hping3 --flood, Nmap
  Defense: SYN Cookies, rate limiting

L3 Network: IP spoof, ICMP attacks, BGP hijack, DNS cache poison
  Tools: hping3 --spoof, Scapy
  Defense: uRPF, DNSSEC, BGP RPKI

L2 Data Link: ARP Spoof, MAC Flood, VLAN Hop, DHCP Starvation
  Tools: arpspoof, bettercap, macof, Yersinia
  Defense: DAI, Port Security, DHCP Snooping

L1 Physical: Cable tap, Evil Twin, Deauth, Fault injection
  Tools: airbase-ng, aireplay-ng
  Defense: Physical security, WPA3, cable shielding

FULL MITM CHAIN EXAMPLE:
  arpspoof → traffic redirect
  sslstrip → HTTPS→HTTP downgrade
  Wireshark → credentials capture!
```

---

## 📻 Pi FM — QUICK REFERENCE
```
Raspberry Pi GPIO Pin 4 → Wire antenna → FM signal!
Software: PiFM, rpitx
Command: sudo ./fm_transmitter -f 100.1 audio.wav

Security context:
  - RF replay attacks (433MHz IoT = garage doors, car keys)
  - Flipper Zero = commercial Pi FM equivalent
  - Unauthorized transmission = ILLEGAL (Wireless Telegraphy Act 1933)
  - Authorized: Lab testing, RF security research with permission
```

---

## 🔐 CRYPTOGRAPHY — NEW ADDITIONS
```
RSA MATH:
  n = p × q (large primes)
  Public key = (n, e)
  Private key = (n, d)
  Encrypt: C = M^e mod n
  Heavy on MCU → ECC preferred for IoT

ECC (Elliptic Curve):
  RSA-2048 ≈ ECC-256 (same security, 4x smaller key)
  IoT firmware signing → ECDSA
  TLS → P-256, Curve25519

CERTIFICATE PINNING:
  Normal: Any CA can sign → MITM possible with rogue cert
  Pinned: Only specific cert/public key accepted
  Bypass: Frida + ssl_pinning_bypass.js (authorized testing)

HMAC = Hash(Key || Message) → Symmetric authentication
Digital Sig = Private key sign, Public key verify → Asymmetric

KEY HIERARCHY:
  Root Key (Secure Element) → Device Identity Key → Session Keys
```

---

## 🏆 INTERVIEW POWER ANSWERS (NEW TOPICS)

**UART to Root Shell:**
> "Multimeter se GPIO pins identify kiye — GND=0V, VCC=3.3V, TX=fluctuating. USB-UART adapter se 115200 baud pe connect kiya. Boot sequence mein U-Boot console access mila. printenv se credentials nikle. Ye typical IoT physical attack vector hai."

**Encrypted Firmware Decrypt:**
> "Device mein manufacturer ka public key ROM mein embedded hota hai. Firmware ECDSA signature se verify hoti hai. Decryption ke liye device ka secure element (ATECC608A) use hota hai — key kabhi plaintext mein bahar nahi aati. Dual-bank flash mein secondary bank pe update apply hoti hai taaki rollback possible rahe."

**MQTT Security Risk:**
> "Port 1883 pe unencrypted MQTT broker agar anonymous access allow kare, `mosquitto_sub -t '#' -v` se saare IoT sensor data visible ho jaata hai — temperature, location, lock status sab kuch. Actuator topics pe publish karke devices control bhi kiye ja sakte hain."

---
*File 15 — Updated Quick Reference Cheat Sheet (New Topics) Complete ✅*
