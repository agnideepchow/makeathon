# VibraGuard 2.0 — Adaptive Intelligent Motor Health Monitoring and Early Anomaly Detection System

**Track:** FAULTWATCH (Track 01)  
**Problem Statement:** FW-02 — Early Warning for Motor Bearing Failure  
**Format:** 36-Hour Hardware + Software Prototype (Makeathon 2027)  
**Estimated Node BOM:** ~₹1,900–₹2,500 (accessible off-the-shelf components, excluding laptop/tools)  
**Anonymity Notice:** This document intentionally omits all team names, member names, emails, phone numbers, and institutional identifiers.

---

## 1. Problem Statement

Electric motors drive pumps, fans, compressors, and production lines across small and medium facilities. Mechanical degradation—imbalance, looseness, misalignment, and progressive bearing wear—often develops without obvious external signs until unexpected failure triggers unplanned downtime and costly repairs.

Conventional maintenance relies either on periodic manual checks (which miss fast-developing issues) or expensive industrial vibration analysers requiring specialist interpretation. Meanwhile, naive fixed-threshold sensors trigger frequent false alarms whenever motor rotational speed (RPM) or load changes.

## 2. Proposed Solution

**VibraGuard 2.0** is an affordable, RPM-aware, edge-first condition monitoring platform that combines embedded sensing, deterministic signal processing, hybrid machine learning, and explainable diagnostics.

Rather than reporting only an opaque warning light, the system tracks **vibration**, **rotational speed (RPM)**, **temperature**, and **auxiliary acoustic trends**, compares measurements against speed-conditioned healthy reference profiles, and explains **which measured signal features changed** relative to baseline.

### Key Innovations
1. **RPM-Aware Condition Analysis:** Normalizes vibration amplitude and tracks 1×/2× shaft-speed harmonics against operating speed, reducing false alerts during normal speed changes.
2. **Hybrid ML Architecture:** Combines unsupervised **Isolation Forest** (unfamiliar anomaly detection trained on healthy baselines) with supervised **Random Forest** (classification of experimentally validated fault conditions), gated by an explicit **unknown / insufficient evidence** state.
3. **Explainable Diagnostics:** Displays top feature deviations (current vs. healthy baseline median) alongside separate anomaly score and classification confidence indicators.
4. **Edge-First Resilience:** Local OLED, LED, and buzzer alerts plus edge threshold detection keep monitoring active even if Wi-Fi drops.
5. **Low-Cost Modular Hardware:** Accessible ESP32 + SPI accelerometer + IR RPM + DS18B20 architecture suitable for small factories, pumps, workshops, and engineering labs.

---

## 3. System Architecture

```text
+-------------------------------------------------------------------+
|                   GUARDED 12V DC MOTOR TEST RIG                   |
|  Motor + Coupling + Bearing Block + Captive Fault Fixture + Guard |
+----+------------------+------------------+-------------------+----+
     |                  |                  |                   |
  ADXL345            INMP441           DS18B20            IR RPM Sensor
(SPI, <=3.2 kHz)   (I2S Acoustic)     (1-Wire Temp)     (3.3V Level-Shifted)
     |                  |                  |                   |
     +------------------+------------------+-------------------+
                                  |
                        +---------v---------+
                        |  ESP32 DevKit V1  |
                        | Burst sampling    |
                        | Sequence counters |
                        | Edge alerts       |
                        | OLED/LED/Buzzer   |
                        +---------+---------+
                                  |
                           Wi-Fi / USB JSON
                                  |
                        +---------v---------+
                        |  Laptop Analytics |
                        | NumPy / SciPy FFT |
                        | Feature pipeline  |
                        | Isolation Forest  |
                        | Random Forest     |
                        | Explainability    |
                        | CSV/SQLite History|
                        +---------+---------+
                                  |
                        +---------v---------+
                        | Streamlit + Plotly|
                        | Live Dashboard    |
                        +-------------------+
```

---

## 4. Hardware Design & Bill of Materials

### 4.1 Sensor & Measurement Strategy
- **Primary Vibration (`ADXL345` over SPI):** Connected via SPI (not low-speed I²C) up to 3.2 kHz ODR (~1.6 kHz Nyquist). Ideal for rotational harmonics (1×/2×), mechanical imbalance, looseness, and broad impact metrics (crest factor, kurtosis).
- **Auxiliary Acoustic (`INMP441` I²S Microphone):** Captures higher-frequency acoustic trend changes beyond accelerometer Nyquist as complementary context.
- **Thermal (`DS18B20` × 2–3):** Contact probes mounted on the bearing housing and motor body with ambient comparison (4.7 kΩ pull-up).
- **Speed (`IR Obstacle Detection Sensor` / `Wheel Encoder Pair`):** Optical pulse counter measuring independent shaft RPM (level-shifted from 5 V to 3.3 V if needed).
- **Optional Load Context (`INA219`):** Tracks motor DC current/power during speed and load sweeps.
- **Future Upgrade Path (`IIS3DWB` / Piezo DAQ):** For industrial multi-kHz rolling-element bearing-envelope diagnostics (BPFO/BPFI/BSF/FTF) when bearing geometry and higher bandwidth hardware are available.

### 4.2 Indicative Node Pin Map (ESP32 DevKit V1)

Verify exact DevKit pinout and avoid strapping pins on check-in:
- **SPI (ADXL345):** SCK `GPIO18`, MISO `GPIO19`, MOSI `GPIO23`, CS `GPIO5`
- **I²S (INMP441):** SCK `GPIO26`, WS `GPIO25`, SD `GPIO33`
- **1-Wire (DS18B20):** DATA `GPIO4` (4.7 kΩ pull-up to 3.3 V)
- **RPM Input:** `GPIO34` (input-only via 3.3 V level shifter / divider)
- **I²C (OLED / optional INA219):** SDA `GPIO21`, SCL `GPIO22`
- **Local Alerts / Controls:** Status LEDs (`GPIO13`/`14`), Buzzer (`GPIO27`), Baseline/Ack Buttons (`GPIO32`/`GPIO35` or `GPIO16`/`17`)

### 4.3 Power & Mechanical Safety
- **Separate Rails:** Dedicated `12V DC Power Adapter (2-5A)` for the `L298N` motor driver; isolated `5V USB Power Adapter (2-3A)` for ESP32 and sensors. Common signal ground only; `1000 µF` bulk decoupling on motor rail and local bypass capacitors on sensors.
- **Inline Emergency Cut-Off:** Accessible toggle switch on motor supply.
- **Rigid Mounting:** `ADXL345` bolted rigidly to the bearing housing (never on thin plastic or foam tape) with axes consistently labeled (X radial, Y tangential, Z axial).
- **Guarded Fault Injection:** Captive, mechanically retained eccentric mass on a dedicated rotor disc covered by a transparent guard. Never use loose nuts or tape on a spinning shaft.

---

## 5. Signal Processing & Hybrid Machine Learning Pipeline

### 5.1 Feature Extraction (Windowed, 50% Overlap)
- **Quality Checks:** Sequence number monotonicity, actual sample count vs. configured ODR, dropped-sample counter, sensor-fault detection.
- **Time Domain:** Mean removal (DC offset), RMS, peak-to-peak, crest factor, skewness, kurtosis.
- **Frequency Domain (Hanning-windowed FFT):** Dominant peak frequency, 1× and 2× shaft-speed amplitudes, harmonic ratios, configurable spectral band energies.
- **Contextual Features:** Measured RPM, bearing/motor/ambient temperature delta, optional motor current, auxiliary acoustic band energy.

### 5.2 Two-Stage Hybrid ML
1. **Model A — Anomaly Detector (`Isolation Forest`):** Trained exclusively on healthy baseline runs across multiple RPM points. Outputs a continuous anomaly score to flag previously unseen deviations without requiring every fault type upfront.
2. **Model B — Condition Classifier (`Random Forest`):** Trained on labelled, independent physical test runs (e.g., `healthy`, `imbalance`, plus `looseness` / `misalignment` / `bearing_anomaly` **only** if physically validated). Includes a confidence/out-of-distribution gate outputting `unknown / insufficient evidence`.
3. **Explainability & Health Index:** Reports top 3 contributing features comparing current value vs. healthy baseline median, alongside an **experimental Motor Health Index** combining normalized anomaly score, vibration RMS ratio, and thermal trend.

### 5.3 Honest Validation Protocol
- Train/test splits separated strictly by **independent run/session**, never random adjacent overlapping windows (prevents data leakage).
- Report confusion matrix, per-class precision/recall/F1, false alarm rate on held-out healthy runs, and detection latency across repeated trials.

---

## 6. Software Dashboard (`Streamlit` + `Plotly` / `Matplotlib`)

1. **Overview Panel:** Device online/offline state, severity badge (`Normal / Warning / Critical / Unknown`), live RPM, temperature, RMS, and experimental Motor Health Index.
2. **Live Monitoring:** Real-time trends for vibration RMS, temperature, RPM, and dropped-sample quality status.
3. **Signal Laboratory:** Raw waveform plot, Hanning-windowed FFT spectrum with live 1× and 2× RPM markers, and healthy-vs-current overlay comparison (explicitly labeling available frequency range).
4. **AI Diagnostics & Explainability:** Predicted class, separate anomaly score and confidence, top contributing features vs. baseline, and safe inspection recommendations.
5. **Test-Run Manager & History:** Labelled run recording (condition, RPM target, notes), historical event timeline, and CSV export.

---

## 7. 36-Hour Hackathon Execution Plan (3-Member Team)

| Phase | Member A (ECE / Embedded) | Member B (AI / ML) | Member C (Software / Mech) | Exit Gate |
|---|---|---|---|---|
| **0–4 h** | Wire ESP32 + ADXL345 SPI + DS18B20 + IR RPM; verify ODR | Define JSON schema & feature extraction script | Assemble guarded rig + mount bearing housing; Streamlit skeleton | Live raw data on laptop |
| **4–10 h** | Stabilize burst sampling, sequence counters, OLED/buzzer | Capture multi-RPM healthy baseline runs | Real-time charts + FFT plot + run recorder | Healthy baseline saved |
| **10–18 h** | Power/noise hardening, offline threshold alerts | Capture controlled imbalance runs; train Isolation Forest + RF | Diagnosis card + history log + explainability view | First live fault detected |
| **18–26 h** | Tune RPM stability & enclosure/safety | Run-separated validation, confusion matrix, unknown gate | Healthy-vs-fault overlay + Motor Health Index | 5/5 repeatable cycles |
| **26–32 h** | Offline Wi-Fi drop test + final safety check | Freeze models & document honest limitations | Polish UI + export report + rehearsal | Demo candidate frozen |
| **32–36 h** | Operate live rig | Walk through FFT/ML evidence | Architecture, impact & pitch rehearsal | Ready to judge |

---

## 8. Live Demonstration Script (3–4 Minutes)

1. **Context:** Introduce FW-02 and show the rigidly mounted sensor, separate power rails, guard, and emergency cutoff.
2. **Healthy Baseline:** Spin motor across two RPMs; show RPM-aware baseline staying green with clean 1× spectrum.
3. **Controlled Fault Injection:** Safely stop motor, install captive eccentric imbalance fixture, replace guard, restart motor.
4. **Detection & Explanation:** Show immediate rise in RMS/kurtosis and 1× harmonic peak, anomaly alert, predicted `imbalance` class, and top contributing features.
5. **Edge Resilience:** Disconnect Wi-Fi and show local OLED/LED/buzzer monitoring continues uninterrupted.
6. **Recovery:** Restore healthy fixture and confirm return toward baseline, plus full timeline in history log.

---

## 9. Explicit Scope & Honesty Boundaries

- Controlled eccentric imbalance is **labelled as imbalance**, never misrepresented as bearing wear.
- Bearing-defect classification is claimed **only** if validated on an actual defective bearing sample or clearly disclosed validated reference dataset.
- Exact **remaining useful life (RUL)** prediction is explicitly out of scope for a 36-hour prototype.
- High-frequency bearing raceway envelope analysis requires higher-bandwidth sensing (`IIS3DWB` / IEPE) and known bearing geometry, documented as the next hardware step.

---

## 10. References

- STMicroelectronics / Analog Devices — *MEMS Vibration Monitoring Fundamentals* (bandwidth, sampling, anti-aliasing, FFT resolution)
- Analog Devices — *ADXL345 Digital Accelerometer Datasheet* (SPI mode & ODR specs)
- Espressif Systems — *ESP32 Technical Reference Manual & GPIO / PCNT Documentation*
- Scikit-learn Documentation — *Isolation Forest & Random Forest Classifiers*
