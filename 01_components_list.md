# VibraGuard 2.0 — Makeathon 2027 Lab Parts List (`05 / COMPONENTS`)

Every item name below matches the **exact text** from the 203-part Makeathon 2027 lab catalog screenshots (`MAKEATHON.zip`).  
Form limit: **40 distinct parts** (`6 / 40 parts` currently saved/unsaved in your screenshots).

---

## 1. Status of Your Current Cart (`6 parts · 11 units`)

| Exact Catalog Name | Current Qty | Recommended Action | Reason |
|---|---:|---|---|
| `ESP32 DevKit V1` | 2 | **Keep (Qty 2)** | 1 primary edge node + 1 spare |
| `ADXL345 Accelerometer` | 2 | **Keep (Qty 2)** | 1 primary bearing-housing mount (SPI) + 1 spare / second axis |
| `DS18B20 Temperature Sensor` | 3 | **Keep (Qty 3)** | Bearing housing, motor body, ambient comparison (+ spare) |
| `INMP441 I2S Microphone` | 2 | **Keep (Qty 2)** | 1 auxiliary acoustic/high-frequency trend sensor + 1 spare |
| `MPU9250 9-axis IMU` | 1 | **Keep (Qty 1)** | Secondary comparison / backup IMU over SPI |
| `MPU6050 Gyroscope and Accelerometer` | 1 | **Remove (optional)** | Redundant once you have `ADXL345` × 2 + `MPU9250` × 1; frees 1 slot |

---

## 2. Complete Recommended Selection (`34 Core + 6 Optional = 40 / 40 Parts`)

### A. Core Electronics, Sensors & Controls (19 parts)

| # | Exact Catalog Name | Qty | Purpose |
|---:|---|---:|---|
| 1 | `ESP32 DevKit V1` | 2 | *(Already in cart)* Edge node + spare |
| 2 | `ADXL345 Accelerometer` | 2 | *(Already in cart)* Primary triaxial vibration sensor (SPI) + spare |
| 3 | `DS18B20 Temperature Sensor` | 3 | *(Already in cart)* Bearing, motor body, ambient temp |
| 4 | `INMP441 I2S Microphone` | 2 | *(Already in cart)* Auxiliary acoustic cue sensor + spare |
| 5 | `MPU9250 9-axis IMU` | 1 | *(Already in cart)* Backup / comparison IMU |
| 6 | `IR Obstacle Detection Sensor` | 2 | Infrared RPM tachometer + spare |
| 7 | `Wheel Encoder Pair` | 1 | Slotted optical disc for cleaner RPM pulse counting |
| 8 | `INA219 DC Current Sensor` | 1 | Optional motor load/current context (I²C) |
| 9 | `Logic Level Shifter (3.3V / 5V)` | 1 | Protects 3.3 V ESP32 GPIO from 5 V IR sensor output |
| 10 | `OLED Display` | 1 | On-rig live status/RPM/alert display for offline demo |
| 11 | `Buzzer Module` | 1 | Local audible fault warning |
| 12 | `LEDs (Assorted Packet)` | 1 | Green / yellow / red local severity indicators |
| 13 | `Push Button / Tactile Switch` | 2 | Baseline capture + alert acknowledge buttons |
| 14 | `Rotary Potentiometer` | 1 | Smooth manual RPM sweep control during demo |
| 15 | `Resistor Assortment Box` | 1 | 4.7 kΩ DS18B20 pull-up, LED current limits, dividers |
| 16 | `Capacitor Assortment Box` | 1 | Local sensor decoupling & motor noise suppression |
| 17 | `1000uF Capacitor` | 2 | Bulk decoupling across motor driver supply |
| 18 | `Diode Assortment (1N4007, 1N4148, Schottky)` | 1 | Flyback & reverse-polarity protection |
| 19 | `Toggle Switch` | 1 | Accessible inline emergency motor power cut-off |

### B. Motor, Power & Cables (6 parts)

| # | Exact Catalog Name | Qty | Purpose |
|---:|---|---:|---|
| 20 | `DC Motor (Centre Shaft)` | 2 | 1 primary test-rig motor + 1 spare |
| 21 | `L298N Motor Driver Module` | 2 | PWM speed control + spare (keeps motor rail isolated) |
| 22 | `12V DC Power Adapter (2-5A)` | 1 | Dedicated motor power supply |
| 23 | `5V USB Power Adapter (2-3A)` | 1 | Clean regulated supply for ESP32 & sensors |
| 24 | `USB-A to Micro-USB Cable` | 2 | Programming/serial data for ESP32 DevKit V1 + spare |
| 25 | `Fuses (Assorted)` | 1 | Overcurrent protection for motor supply |

### C. Mechanical Rig, Prototyping & Safety (9 parts)

| # | Exact Catalog Name | Qty | Purpose |
|---:|---|---:|---|
| 26 | `Bearings, Shaft Couplers and Collars` | 2 | Rigid bearing housing + coupling for test bench |
| 27 | `Acrylic / Foam Board / Plywood Sheet` | 2 | 1 rigid base plate + 1 transparent guard cover |
| 28 | `M3 / M4 Screws, Nuts, Spacers and Standoffs` | 1 | Rigid bolted sensor mount, motor bracket, captive fixture |
| 29 | `Perfboard / General-Purpose PCB` | 1 | Secure soldered interconnects (avoid loose breadboards on rig) |
| 30 | `Pin Headers (Male Berg Strip)` | 2 | Modular socketed board mounting on perfboard |
| 31 | `Screw Terminal Blocks` | 1 | Vibration-safe motor/power terminations |
| 32 | `Dupont / JST Connector Kit (with Crimp Pins)` | 1 | Locking connectors that won't vibrate loose |
| 33 | `Jumper Wires (M-M, M-F, F-F)` | 1 | Rapid bench prototyping & validation |
| 34 | `Safety Glasses` | 3 | Eye protection for all 3 members during powered rotor tests |

### D. Optional Final 6 Slots (Fill up to `40 / 40` based on what you aren't bringing)

| # | Exact Catalog Name | Qty | When to Add |
|---:|---|---:|---|
| 35 | `Hook-Up / Silicone Wire Assortment` | 1 | Flexible wiring routed away from rotating parts |
| 36 | `Heat-Shrink Tubing` | 1 | Strain relief and safe insulation |
| 37 | `Tape, Zip Ties and Velcro` | 1 | Cable management on rig |
| 38 | `MicroSD Card (8-32GB)` | 1 | Offline edge logging backup if Wi-Fi drops |
| 39 | `SD Card Reader Module` | 1 | Pairs with MicroSD for offline telemetry buffering |
| 40 | `LM2596 DC-DC Buck Converter` | 1 | Regulated step-down rail if powering logic off 12 V |

> **Shared Bench Tools Note:** Request `Soldering Iron / Soldering Station`, `Solder Wire`, `Solder Wick`, `Digital Multimeter`, `Hand Tool Kit (Cutters, Strippers, Pliers, Screwdrivers)`, `Helping Hands / PCB Holder`, and `Solderless Breadboard (Medium)` only if the venue doesn't already provide them at every table — swap out optional items #38–40 (or `MPU9250`/`INA219`) to stay within the 40-part cap.

---

## 3. Custom Parts / Pre-Event Items (Not in the Lab Catalog)

Add these via the custom-part input on `05 / COMPONENTS` **only if needed**, or procure them independently before the event:

- **Captive Eccentric Mass / Imbalance Test Disc** (Qty 1) — positively retained rotor disc attachment for safe, repeatable imbalance injection *(never tape loose nuts to a spinning shaft)*.
- **Transparent Polycarbonate Safety Guard** (Qty 1) — safer than thin acrylic/foam board if testing higher speeds.
- **Known-Defective Bearing Cartridge** (Qty 1, optional stretch) — only needed if demonstrating physical bearing damage directly; otherwise label the test fault strictly as mechanical imbalance/looseness.
- **ST IIS3DWB Wide-Bandwidth SPI Accelerometer Breakout** (Qty 1, optional pre-event upgrade) — not stocked in the lab; only procure if the team wants validated multi-kHz rolling-element bearing envelope analysis beyond `ADXL345`.
- **Hand Tachometer** (Qty 1, optional verification tool) — to validate IR RPM readings within ±2%.

---

## 4. Don't Forget

1. Tap **`SAVE LIST →`** on `05 / COMPONENTS` after updating your selections (your screenshot shows `Unsaved changes`).
2. Verify `DC Motor (Centre Shaft)` voltage/stall current matches `L298N` and `12V DC Power Adapter (2-5A)` at check-in.
3. Double-check `ESP32 DevKit V1` USB connector type on allotment day (Micro-USB vs USB-C).
