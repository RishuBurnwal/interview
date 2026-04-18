# ⚡ 10 — ELECTRONICS BASICS: CV, IC, RAM/ROM/FLASH, IC KITS, MULTIMETER
> **Rishu Kumar | Junior IoT Security Analyst Interview Prep | Round 2**

---

# PART 1: CV — COMPUTER VISION IN IoT

## 📷 CV (COMPUTER VISION) KYA HOTA HAI?

**Computer Vision** = Computers ko "aankhein" dena — images aur videos se real-world information extract karna.

### Real-Life Example 🌍
Jaise tera dimaag instantly pehchaanta hai — "ye sher hai, ye insaan hai, traffic signal red hai" — Computer Vision algorithms same kaam karte hain pixels ke basis pe.

### IoT Mein CV Ka Use:
| Device | CV Use | How |
|--------|--------|-----|
| Smart Doorbell | Face recognition | Camera + CV model |
| Factory Robot | Object detection | Conveyor belt pe defect detect |
| Smart Camera | Motion detection | Pixel change analysis |
| Autonomous Car | Lane detection | Edge detection algorithms |
| Drone | Obstacle avoidance | Depth estimation |
| Retail CCTV | People counting | Crowd analysis |

### CV Kaise Kaam Karta Hai (Simple Steps):
```
Image/Video Frame
      ↓
Preprocessing (resize, normalize, denoise)
      ↓
Feature Extraction (edges, corners, colors)
      ↓
Model/Algorithm (CNN, YOLO, OpenCV)
      ↓
Output (classification, detection, segmentation)
```

### Security Risks in IoT CV:
- **Adversarial Attacks:** Image mein invisible noise add karo → model wrong classify kare
- **Camera Feed Hijack:** Unencrypted RTSP stream intercept karo
- **Model Inversion:** Model se training data reverse engineer karo
- **Privacy:** GDPR violation — biometric data (faces) store karna

---

# PART 2: IC — INTEGRATED CIRCUIT DEEP DIVE

## 🔬 IC INTERNALS — KAISE BANTA HAI?

IC ek **semiconductor wafer** (usually Silicon) pe bana hota hai:

```
Silicon Wafer
    ↓
Photolithography (UV light se circuit "print" karo)
    ↓
Doping (N-type aur P-type regions banao)
    ↓
Metal Layers (interconnects — wires on chip)
    ↓
Testing
    ↓
Packaging (plastic/ceramic package mein seal)
    ↓
Final IC Chip
```

### IC Ke Package Types:
| Package | Full Form | Look | Use |
|---------|-----------|------|-----|
| DIP | Dual In-line Package | Rectangular, 2 rows of pins | Arduino, breadboard |
| SMD | Surface Mount Device | Flat, soldered directly | Modern PCBs |
| BGA | Ball Grid Array | Balls under chip | Processors, SoC |
| QFP | Quad Flat Package | Pins on 4 sides | Microcontrollers |
| SOP | Small Outline Package | SMD, compact | Consumer electronics |

### Logic Families:
| Family | Voltage | Speed | Power | Use |
|--------|---------|-------|-------|-----|
| TTL | 5V | Fast | High | Old digital |
| CMOS | 3.3/5V | Medium | Very Low | Microcontrollers, IoT |
| ECL | -5.2V | Very Fast | High | High-speed comms |

### IC Categories:
```
ICs
├── Analog ICs
│   ├── Op-Amps (LM741, TL071)
│   ├── Voltage Regulators (7805, LM317)
│   └── Comparators
├── Digital ICs
│   ├── Logic Gates (AND, OR, NOT — 74xx series)
│   ├── Flip-Flops (memory elements)
│   ├── Counters & Registers
│   └── Microcontrollers (ATmega, STM32)
└── Mixed Signal
    ├── ADC (Analog to Digital Converter)
    └── DAC (Digital to Analog Converter)
```

---

# PART 3: CV (CAPACITOR + VOLTAGE) — ELECTRONICS BASICS

## ⚡ BASIC ELECTRONIC COMPONENTS

### Capacitor (C):
**Kya hai?** Charge store karta hai — temporary battery ki tarah.

**Kaise kaam karta hai?**
```
Charging: Current → Capacitor → Stores charge (plates pe)
Discharging: Capacitor → Releases charge → Circuit ko
```

**Unit:** Farad (F) — practically microfarad (μF) ya picofarad (pF)

**IoT mein use:**
- Power supply filtering (voltage smooth karna)
- Decoupling (IC ko stable voltage dena)
- Timer circuits (555 timer IC mein)
- Sensor signal conditioning

**Types:**
| Type | Polarized? | Value Range | Use |
|------|-----------|-------------|-----|
| Electrolytic | Yes (+/- matter) | 1μF – 10000μF | Power supply |
| Ceramic | No | 1pF – 100nF | Signal filtering |
| Tantalum | Yes | 0.1μF – 100μF | Compact, stable |
| Film | No | 1nF – 10μF | Audio, precision |

### Voltage (V) aur Voltage Regulators:

**Voltage kya hai?** Electric potential difference — "pressure" jo current ko push karta hai.

**Voltage Regulator:** Input voltage unstable hoti hai → Regulator constant output deta hai.

| Regulator | Input | Output | Current | Use |
|-----------|-------|--------|---------|-----|
| 7805 | 7-35V | 5V fixed | 1A | Arduino power |
| 7833 | 5-35V | 3.3V fixed | 1A | ESP8266/ESP32 |
| LM317 | Adj. | 1.2-37V | 1.5A | Adjustable |
| LDO | Low dropout | Various | Various | Battery-powered IoT |

---

# PART 4: RAM, ROM, FLASH — COMPLETE TECHNICAL DEEP DIVE

## 💾 MEMORY ARCHITECTURE IN IoT DEVICES

### How Memory Works at Hardware Level:

#### SRAM (Static RAM):
```
6 Transistors per cell (flip-flop):
  ┌──M1──M3──┐
  │          │
  Q ──M5──  Q̄ ──M6── VDD
  │          │
  └──M2──M4──┘
  
Stores bit as long as power ON
Fast (no refresh needed) but expensive
```

#### DRAM (Dynamic RAM):
```
1 Transistor + 1 Capacitor per cell:
  BL ──── T ──── C (capacitor holds charge = 1 or 0)
  
Must refresh every few milliseconds (charge leaks)
Cheap, dense → Used in Raspberry Pi (GB range)
```

#### Flash Memory (NAND vs NOR):

| Feature | NAND Flash | NOR Flash |
|---------|------------|-----------|
| Cell connect | Series | Parallel |
| Read speed | Slower | Faster |
| Write/Erase | Faster | Slower |
| Density | Higher | Lower |
| Cost | Cheaper | Expensive |
| Use | Storage (SD, USB, SSD) | Code execution (bootloader) |
| IoT use | Firmware bulk storage | Boot code execution |

**Flash Memory Erase Cycle:**
```
Write: Charge stored in floating gate transistor
Erase: High voltage removes charge
Wear: Each erase cycle damages cell → ~10,000-100,000 cycles
Wear Leveling: Controller distributes writes evenly
```

### Memory Map in Typical MCU (STM32):
```
0x00000000 ─── Flash Memory (Code Storage)
              ├── Bootloader (first 16KB — read protected)
              ├── Application Code
              └── Config/Parameters
0x20000000 ─── SRAM (Runtime Variables)
              ├── Stack (grows down)
              └── Heap (grows up)
0x40000000 ─── Peripherals (GPIO, UART, SPI registers)
0xE0000000 ─── Core Peripherals (NVIC, SysTick)
```

---

# PART 5: IC KITS — STARTER KITS FOR IoT/EMBEDDED

## 🧰 POPULAR IC KITS AUR UNKA CONTENT

### Arduino Starter Kit:
```
Components:
├── Arduino Uno board (ATmega328P MCU)
├── Breadboard (solderless prototyping)
├── LEDs (Red, Green, Yellow)
├── Resistors (220Ω, 1kΩ, 10kΩ)
├── Push buttons
├── Potentiometer (variable resistor)
├── Temperature sensor (TMP36 ya LM35)
├── Servo motor
├── LCD display (16x2)
├── Buzzer
├── Jumper wires
└── USB cable
```

### IoT Security Lab Kit (Professional):
```
Security Testing ke liye:
├── Raspberry Pi 4 (main processing unit)
├── USB-to-UART adapter (serial console access — IoT device hack)
├── JTAG programmer (debug interface)
├── Logic Analyzer (SPI/I2C/UART signals capture)
├── SDR (Software Defined Radio — RF signals)
├── Flipper Zero (multi-purpose hacking tool)
├── HackRF One (RF analysis)
├── Bus Pirate (protocol analyzer)
└── Multimeter + Oscilloscope
```

### Important ICs in IoT Security:
| IC | Function | Security Relevance |
|----|----------|-------------------|
| ATECC608A | Crypto co-processor | Secure key storage, certificate management |
| TPM 2.0 | Trusted Platform Module | Secure boot, attestation |
| STSAFE | Secure element | IoT device authentication |
| NXP SE050 | Secure element | PKI operations for IoT |
| MAX32xxx | ARM MCU with security | Secure boot, tamper detection |

---

# PART 6: MULTIMETER — PURPOSE & USE

## 🔧 MULTIMETER KYA HOTA HAI?

**Multimeter** ek multi-purpose electrical measurement tool hai jo voltage, current, resistance (aur aur bhi) measure karta hai.

### Multimeter Ke Main Functions:

```
Multimeter
├── DC Voltage (V⎓) — Battery, power supply voltage
├── AC Voltage (V~) — Wall socket voltage (220V India)
├── DC Current (A⎓) — Current flow measure
├── Resistance (Ω) — Component resistance
├── Continuity (🔊) — Circuit complete hai ya nahi (beep)
├── Diode Test (▷|) — Diode working hai ya nahi
├── Capacitance (F) — Capacitor value
├── Frequency (Hz) — Signal frequency
└── Temperature (°C) — With probe
```

### IoT Security Testing Mein Multimeter Ka Use:

#### 1. UART Pins Identify Karna:
```
Problem: IoT device mein UART pins identify karne hain (TX, RX, GND, VCC)
Method:
  Step 1: Multimeter → DC Voltage mode
  Step 2: GND pin dhundho — 0V hoga continuously
  Step 3: VCC pin — constant 3.3V ya 5V
  Step 4: TX pin — booting ke waqt voltage fluctuate karega (data transmit)
  Step 5: RX pin — usually 3.3V/5V idle mein
```

#### 2. Power Supply Check:
```
Device ko proper voltage mil rahi hai ya nahi?
Red probe → Positive terminal
Black probe → GND
Read voltage → 3.3V? 5V? 12V?
```

#### 3. Continuity Test:
```
Kya do points connected hain?
Mode: Continuity (beep icon)
Touch probes to points
Beep = Connected
No beep = Open circuit / broken trace
```

#### 4. Solder Joint Quality Check:
```
PCB ke do nearby pads short hue hain ya nahi?
Continuity mode → check karo
Beep ho toh = Solder bridge (short circuit) — problem!
```

#### 5. Voltage Glitching Preparation:
```
Voltage glitching attack ke liye exact voltage thresholds dhundho
MCU ke VCC pe measure karo during operation
Glitch: VCC ko briefly drop karo → MCU skip security checks
```

### Multimeter Safety:
- **Kabhi AC voltage mein resistance mat mapo** → Multimeter damage/explosion!
- **Current maapte waqt** — meter circuit mein series mein hona chahiye, parallel mein nahi
- **Maximum rating check karo** — 1000V DC, 750V AC typical maximum
- **Fuse protect karta hai** — overload hone pe fuse blow hoti hai

### Digital vs Analog Multimeter:
| Feature | Digital (DMM) | Analog |
|---------|--------------|--------|
| Display | LCD numbers | Needle |
| Accuracy | High | Lower |
| Auto-range | Available | Manual |
| Cost | Moderate | Low |
| IoT use | Preferred | Basic checks |

---

## ❓ EXPECTED INTERVIEW QUESTIONS WITH ANSWERS

**Q1: Multimeter se UART pins kaise identify karte hain?**
> A: Multimeter ko DC Voltage mode mein karo. GND = 0V. VCC = Constant 3.3V/5V. TX pin = Booting ke waqt voltage fluctuate hogi (data transmit ho raha hai). RX = Usually idle pe high (3.3V). Phir USB-to-UART adapter se connect karo aur serial console access karo.

**Q2: NAND aur NOR Flash mein kya fark hai?**
> A: NAND cheaper aur denser hai — bulk storage ke liye (firmware, data). NOR faster read speed ke saath code execute kar sakta hai directly — bootloader NOR mein store hota hai. Modern IoT mein NAND Flash common hai, lekin secure bootloader NOR mein hota hai.

**Q3: Continuity test kab use karte hain IoT security mein?**
> A: PCB pe solder bridges check karne, UART/JTAG pins trace karne, ground planes identify karne, aur physical tamper detection mechanisms check karne ke liye. Ek unexplained connection = possible debug interface ya security bypass point.

**Q4: IC package type security pe kaise affect karta hai?**
> A: DIP package — pins clearly visible, easy to probe (security risk in lab). BGA — balls under chip, probing bahut difficult (tamper resistant). QFP — side pins, moderate difficulty. Security-conscious design mein BGA preferred hai physical attacks ke against.

---
*File 10 — Electronics Basics (CV/IC/RAM-ROM-Flash/IC Kits/Multimeter) Complete ✅*
