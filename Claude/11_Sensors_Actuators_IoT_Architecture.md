# 🌐 11 — SENSORS, ACTUATORS, IoT ARCHITECTURE & COMMUNICATION
> **Rishu Kumar | Junior IoT Security Analyst Interview Prep | Round 2**

---

# PART 1: SENSORS vs ACTUATORS

## 🎯 FUNDAMENTAL DIFFERENCE

```
SENSOR  = Environment → Data → Device    (Input device — "sunna")
ACTUATOR = Device → Action → Environment (Output device — "karna")
```

### Real-Life Example 🌍
**Smart Home:**
- **Sensor:** Temperature sensor bolta hai "Room 35°C hai"
- **Actuator:** AC unit turn ON ho jaata hai (cooling karta hai)

```
Physical World ──[SENSOR]──► MCU/Processor ──[ACTUATOR]──► Physical World
(temperature, light,         (processes data)   (motor, LED,
 pressure, motion)                               speaker, relay)
```

---

## 📡 SENSORS — COMPLETE GUIDE

### Sensor Kya Karta Hai?
Physical parameter (temperature, light, pressure, motion) ko **electrical signal** (voltage/current) mein convert karta hai.

### Sensor Types by Parameter:

| Sensor Type | Kya Measure Karta Hai | Examples | IoT Use |
|------------|----------------------|----------|---------|
| Temperature | Heat/Cold | DHT11, DHT22, DS18B20, LM35 | HVAC, cold chain |
| Humidity | Moisture in air | DHT11, DHT22, SHT31 | Weather, agriculture |
| Pressure | Gas/liquid pressure | BMP280, BME680 | Weather, altitude |
| Motion (PIR) | Infrared from humans | HC-SR501 | Security alarm |
| Ultrasonic | Distance (sound echo) | HC-SR04 | Obstacle detection |
| Light (LDR) | Light intensity | LDR, BH1750, VEML7700 | Auto brightness |
| Gas | Chemical presence | MQ-2(smoke), MQ-7(CO), MQ-135(air) | Safety systems |
| Accelerometer | Movement/tilt | MPU-6050, ADXL345 | Wearables, drones |
| Gyroscope | Rotation rate | MPU-6050 | Drones, gaming |
| Magnetometer | Magnetic field | HMC5883L | Compass, navigation |
| Camera | Visual | OV7670, Raspberry Pi Camera | CV, surveillance |
| RFID | Radio frequency tags | RC522 | Access control |
| Fingerprint | Biometric | R307, AS608 | Authentication |
| Microphone | Sound | MEMS microphone | Voice assistant |
| Current | Electrical current | ACS712, INA219 | Power monitoring |

### Sensor Output Types:
```
Analog Output: Continuous voltage (0-3.3V or 0-5V)
  → Need ADC to convert to digital
  Example: LM35 temperature, LDR light sensor

Digital Output: HIGH/LOW (3.3V or 0V)
  → Direct to MCU GPIO pin
  Example: PIR motion sensor, button

Serial Protocol: Data packets
  → UART, SPI, I2C, 1-Wire
  Example: DHT22 (1-Wire), BMP280 (I2C)
```

### Sensor Accuracy vs Precision:
```
Accuracy = Sahi value ke kitna kareeb hai (trueness)
Precision = Repeated measurements kitni consistent hain

Accurate but not precise:  x  .  x  .  x (near center, spread out)
Precise but not accurate:  xxx (clustered but off-center)
Both:                      xxx (clustered at center) ← Ideal
```

---

## ⚙️ ACTUATORS — COMPLETE GUIDE

### Actuator Kya Karta Hai?
Electrical signal ko **physical action** mein convert karta hai.

### Actuator Types:

| Actuator | Kya Karta Hai | Examples | IoT Use |
|----------|---------------|----------|---------|
| LED | Light emit karta hai | Red, RGB, WS2812B | Status indicator |
| Buzzer | Sound emit karta hai | Passive, Active | Alarm, notification |
| Relay | High-power switch | SRD-05VDC | AC appliance control |
| DC Motor | Rotation (continuous) | N20, DC gear motor | Fans, wheels |
| Servo Motor | Precise angular position | SG90, MG996R | Robot arms, locks |
| Stepper Motor | Precise steps | NEMA17, 28BYJ-48 | CNC, 3D printer |
| Solenoid | Linear push/pull | 12V solenoid | Door locks, valves |
| LCD/OLED Display | Visual output | 16x2 LCD, SSD1306 | User interface |
| Speaker | Audio output | 8Ω speaker | Voice alerts |
| Heater/Cooler | Temperature control | Peltier module | Temperature regulation |

### Relay — Important for Security:
```
Relay = Electrically controlled switch
       MCU (3.3V/5V low power) → Relay → Controls 230V AC appliance

Security Issue: Relay stuck closed = Appliance always ON
Security Issue: Relay control line manipulated = Unauthorized access
Example: Smart door lock relay hacked → door always unlocked!
```

---

## 🏗️ IoT ARCHITECTURE — COMPLETE FRAMEWORK

### IoT Architecture Ke Models:

#### 3-Layer Architecture (Simple):
```
┌─────────────────────────────────┐
│     Application Layer           │  ← User interface, cloud apps
│     (Cloud, Mobile App, Web)    │
├─────────────────────────────────┤
│     Network Layer               │  ← Data transport
│     (Internet, WiFi, 4G, LoRa)  │
├─────────────────────────────────┤
│     Perception Layer            │  ← Physical devices
│     (Sensors, Actuators, MCU)   │
└─────────────────────────────────┘
```

#### 5-Layer Architecture (Detailed — Industry Standard):
```
┌──────────────────────────────────────────┐
│  5. Business Layer                       │
│     Business models, profit, analytics   │
├──────────────────────────────────────────┤
│  4. Application Layer                    │
│     Smart home app, industrial dashboard │
├──────────────────────────────────────────┤
│  3. Middleware Layer                     │
│     MQTT broker, data processing, cloud  │
├──────────────────────────────────────────┤
│  2. Network Layer                        │
│     WiFi, Zigbee, Bluetooth, 5G, LoRa   │
├──────────────────────────────────────────┤
│  1. Perception Layer                     │
│     Sensors, Actuators, MCU, Firmware   │
└──────────────────────────────────────────┘
```

### Each Layer Security Attacks & Defense:

| Layer | Attack | Defense |
|-------|--------|---------|
| Perception | Physical tamper, firmware injection, UART/JTAG exploit | Secure boot, physical hardening, debug disable |
| Network | Traffic interception, MITM, replay attack | TLS/DTLS encryption, VPN, certificate pinning |
| Middleware | API injection, unauthorized access | Authentication, rate limiting, input validation |
| Application | XSS, SQLi, IDOR | OWASP Top 10 mitigations, WAF |
| Business | Data exfiltration, logic manipulation | Access controls, audit logs, anomaly detection |

---

## 📡 IoT DEVICE COMMUNICATION PROTOCOLS

### Comparison Overview:
```
Short Range  ←──────────────────────────────→  Long Range
Bluetooth  Zigbee  Z-Wave  WiFi  LTE-M  NB-IoT  LoRa  Sigfox
10m         100m   100m   100m   10km    10km    15km   50km

High Bandwidth ←──────────────→ Low Bandwidth
WiFi > Bluetooth > Zigbee > LoRa > Sigfox
```

---

### 1. WiFi (IEEE 802.11)
```
Range: ~100m (indoor less)
Bandwidth: Up to 9.6 Gbps (WiFi 6)
Power: HIGH (battery devices ke liye bad)
Security: WPA2/WPA3
Use: Smart speakers, security cameras, routers
Port: TCP/UDP over IP

Security Attacks:
  - Evil Twin AP
  - WPA2 Handshake Capture + Offline Crack
  - PMKID Attack (no handshake needed)
  - Deauthentication Attack (802.11 management frames unprotected)
  - KRACK (WPA2 Key Reinstallation)
```

### 2. Bluetooth & BLE (Bluetooth Low Energy)
```
Range: 10m (Classic), 100m+ (BLE 5.0)
Bandwidth: 1-3 Mbps (Classic), 125kbps-2Mbps (BLE)
Power: Medium (Classic), Very Low (BLE)
Security: AES-128 encryption, pairing codes
Use: Wearables, IoT sensors, earbuds, medical

Profiles: HID (keyboards), A2DP (audio), GATT (BLE data)
Security Attacks:
  - BlueSnarfing: Unauthorized data access
  - BlueJacking: Unsolicited messages
  - BIAS Attack (Bluetooth Impersonation)
  - Eavesdropping (unencrypted BLE advertisements)
  - BLE MITM during pairing (no passkey protection)
  
Tool: Ubertooth One, BLE scanner apps, btlejack
```

### 3. Zigbee (IEEE 802.15.4)
```
Range: 10-100m
Bandwidth: 250 kbps
Power: Very Low (years on battery)
Security: AES-128, network key + link key
Use: Smart bulbs, sensors, smart home (Hue, Ikea Tradfri)
Mesh: Yes — devices relay each other's messages

Security Attacks:
  - Network Key Sniffing (during join process)
  - Replay Attacks
  - Zigbee Touchlink Factory Reset (range < 10cm)
  - Unsecured network join
  
Tool: RZUSBSTICK, Wireshark with Zigbee plugin, killerbee
```

### 4. Z-Wave
```
Range: 100m
Bandwidth: 100 kbps
Power: Low
Security: AES-128, S2 security framework (strong)
Use: Smart locks, alarms, premium smart home
Frequency: 868 MHz (EU), 908 MHz (US)
Mesh: Yes

Security: Stronger than Zigbee by default
Attack surface: Limited, S2 is robust
```

### 5. MQTT (Message Queuing Telemetry Transport)
```
NOT a radio protocol — application layer protocol over TCP/IP

Model: Publish-Subscribe via Broker
  Publisher (sensor) → [MQTT Broker] → Subscriber (app)

Port: 1883 (unencrypted), 8883 (TLS encrypted)
Power: Lightweight, ideal for IoT
Use: All IoT platforms (AWS IoT, Google IoT Core, Mosquitto)

Topics: Hierarchical  e.g., home/bedroom/temperature
QoS Levels:
  QoS 0 = Fire and forget (no guarantee)
  QoS 1 = At least once (possible duplicates)
  QoS 2 = Exactly once (slowest, most reliable)

Security Attacks:
  - Unauthenticated Broker (no username/password)
  - Plaintext over port 1883 → credentials sniff
  - Topic enumeration (wildcard # subscribe)
  - MQTT injection via malformed topics
  - Insecure retained messages
  
Attack Example:
  mosquitto_sub -h 192.168.1.1 -t "#" → ALL topics subscribe!
  (if broker has no authentication)
```

### 6. CoAP (Constrained Application Protocol)
```
REST API jaisa lekin UDP pe — lightweight
Port: 5683 (UDP), 5684 (DTLS encrypted)
Use: Constrained devices, M2M communication

Security: DTLS (Datagram TLS over UDP)
Attacks: Amplification attacks (UDP spoofing), resource exhaustion
```

### 7. LoRa / LoRaWAN
```
Range: 2-15km (urban), up to 50km (rural)
Bandwidth: 0.3-50 kbps (very low)
Power: Extremely low (10+ years battery)
Security: AES-128, NwkSKey + AppSKey
Use: Smart meters, agriculture, GPS tracking, smart city

Architecture:
  End Device → [Gateway] → [Network Server] → [Application Server]

Security Attacks:
  - Bit flipping (if MIC not checked properly)
  - Replay attacks (if frame counter not enforced)
  - Gateway compromise → all traffic exposed
  - Join request replay
  
Unique Attack: LoRa devices ka range bahut zyada hai → attacker physically
closer nahi hona padta → remote attacks easy
```

### 8. NB-IoT / LTE-M (Cellular IoT)
```
Range: Cellular network range
Bandwidth: 200 kbps (NB-IoT), 1 Mbps (LTE-M)
Power: Low (NB-IoT), Medium (LTE-M)
Security: SIM-based, cellular network security
Use: Smart meters, asset tracking, wearables

Security: Inherits cellular security (strong) + SIM cloning risk
```

### 9. RFID (Radio Frequency Identification)
```
Frequency Ranges:
  LF (125 kHz): Animal tags, old access cards (HID Prox)
  HF (13.56 MHz): NFC, Mifare cards, contactless payment
  UHF (860-960 MHz): Supply chain, long-range asset tracking

Security Attacks:
  - Cloning (copy card data): LF/old HF cards very vulnerable
  - Replay attacks: Capture + replay authentication
  - Eavesdropping: Read card data without physical contact
  - Relay attacks: Card reader aur card ke beech MITM (long-range)
  - Brute force: Some cards weak keys use karti hain

Tool: Flipper Zero (RFID read/write/emulate), Proxmark3
Vulnerable: EM4100, HID Prox (125kHz) — easily clonable
Secure: MIFARE DESFire EV2, ISO 14443-4 with crypto
```

### 10. NFC (Near Field Communication)
```
Range: <10cm
Based on: HF RFID (13.56 MHz)
Use: Contactless payment, file sharing, access cards

Modes:
  Reader/Writer: Card/tag se data read
  Card Emulation: Phone behaves as card
  P2P: Device-to-device

Security:
  - Eavesdropping: Very hard (<10cm range)
  - Relay attacks: Possible with specialized equipment
  - Malicious NFC tags: Tag se malicious URL open karao
```

---

## ❓ EXPECTED INTERVIEW QUESTIONS

**Q1: Sensor aur Actuator mein basic difference kya hai?**
> A: Sensor input device hai — environment se data collect karta hai aur electrical signal mein convert karta hai (temperature sensor, PIR motion sensor). Actuator output device hai — electrical signal ko physical action mein convert karta hai (motor, relay, servo). Together ye IoT ka sense-and-respond loop banate hain.

**Q2: MQTT kya hai aur security risks kya hain?**
> A: MQTT publish-subscribe messaging protocol hai IoT ke liye. Broker ke through sensors aur applications communicate karte hain. Security risks: Port 1883 pe encryption nahi hoti, authentication optional hai, wildcard subscription se saari topics expose ho sakti hain, insecure brokers publicly accessible hote hain.

**Q3: Zigbee aur Z-Wave mein security difference?**
> A: Z-Wave S2 framework zyada secure hai — mandatory encryption, authenticated key exchange. Zigbee mein historically network key sniffing possible tha joining process mein. Modern Zigbee 3.0 better hai lekin Z-Wave security baseline higher hai.

**Q4: LoRa devices kyun interesting target hain for attackers?**
> A: 15-50km range hai — attacker ko physically nearby nahi hona padta. Low bandwidth hone ke bavajood replay attacks aur frame manipulation possible hain agar counter properly enforce nahi kiya. Gateway compromise se poori LoRaWAN network exposed.

**Q5: IoT architecture ke 5 layers kaunse hain aur unke attacks?**
> A: Perception (sensor tampering, UART exploit), Network (MITM, traffic sniff), Middleware (API attacks, unauthorized access), Application (web vulnerabilities), Business (data exfiltration, logic manipulation). Security in depth — har layer pe defense zaroori hai.

---
*File 11 — Sensors, Actuators, IoT Architecture, Communication Complete ✅*
