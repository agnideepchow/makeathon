# VibraGuard 2.0 — Makeathon 2027 (`FAULTWATCH` / `FW-02`)

**Adaptive, RPM-aware, edge-first motor condition monitoring and early anomaly detection.**

This repository contains the planning, submission, hardware parts list, and development blueprint for our Makeathon 2027 prototype targeting **Track 01: FAULTWATCH — FW-02 (Early Warning for Motor Bearing Failure)**.

---

## Repository Contents

| Document | Purpose |
|---|---|
| [01_components_list.md](01_components_list.md) | Makeathon 2027 lab catalog parts selection (`05 / COMPONENTS`, 34 core + 6 optional = 40/40 parts) and custom pre-event items |
| [02_submission_form_text.md](02_submission_form_text.md) | Anonymous submission form copy (`06 / SUBMISSION`): project title and solution summary |
| [03_VibraGuard_2_0_Proposal_Anonymous.md](03_VibraGuard_2_0_Proposal_Anonymous.md) | Full anonymous technical proposal for the 36-hour **VibraGuard 2.0** prototype |
| [DEVELOPMENT_BLUEPRINT.md](DEVELOPMENT_BLUEPRINT.md) | Extended **BearingGuard AI** architecture blueprint (ESP32-S3, IIS3DWB upgrade path, MQTT/Mosquitto, FastAPI, PostgreSQL, Next.js) |

> **Naming note:** The Makeathon 2027 submission docs (`01`–`03`) describe **VibraGuard 2.0** scoped to the venue lab catalog hardware and a Streamlit/Plotly analytics dashboard. `DEVELOPMENT_BLUEPRINT.md` serves as the extended engineering blueprint (**BearingGuard AI**) covering an optional wide-band sensor and full-stack service architecture.

---

## Problem Statement

Electric motors drive pumps, fans, compressors, and small industrial equipment. Mechanical degradation—imbalance, looseness, misalignment, and progressive bearing wear—often develops silently until sudden failure causes unplanned downtime. Industrial vibration analysers are costly, while simple fixed-threshold monitors trigger false alarms whenever motor RPM or load changes.

## Solution Overview

An affordable, edge-first monitoring node mounted rigidly to a motor bearing housing that:

1. Measures **triaxial vibration**, **rotational speed (RPM)**, **temperature**, and optional **acoustic trends / motor current**.
2. Extracts windowed time- and frequency-domain features (DC removal, RMS, peak, crest factor, kurtosis, Hanning FFT, 1×/2× shaft-speed harmonics, band energies).
3. Runs a **two-stage hybrid ML pipeline**:
   - **Isolation Forest** trained on healthy baselines for unseen anomaly detection.
   - **Random Forest** trained on run-separated physical test sessions (plus an explicit `unknown / insufficient evidence` gate).
4. Explains alerts by showing **which measured features deviated** from the healthy baseline median.
5. Keeps monitoring locally (OLED, LEDs, buzzer, edge thresholds) if Wi-Fi disconnects.

---

## System Snapshot

### Makeathon Lab Prototype (`VibraGuard 2.0`)
- **MCU:** `ESP32 DevKit V1` (1 primary + 1 spare)
- **Vibration:** `ADXL345` over SPI (up to 3.2 kHz ODR; ~1.6 kHz Nyquist)
- **Auxiliary Acoustic:** `INMP441` I²S microphone
- **Thermal:** `DS18B20` probes (bearing housing, motor body, ambient)
- **Speed:** `IR Obstacle Detection Sensor` / `Wheel Encoder Pair` (level-shifted to 3.3 V)
- **Optional Load Context:** `INA219` DC current sensor
- **Rig & Safety:** Guarded 12 V DC motor with `L298N` driver, separate 5 V logic supply, inline emergency cut-off switch, and captive eccentric-mass fixture
- **Analytics & UI:** Python (`NumPy`, `SciPy`, `scikit-learn`), `Streamlit` + `Plotly` / `Matplotlib`

### Extended Upgrade Path (`DEVELOPMENT_BLUEPRINT.md`)
- **MCU & Wide-Band Sensor:** `ESP32-S3` + `ST IIS3DWB` SPI accelerometer (subject to pre-event validation)
- **Backend Stack:** Eclipse Mosquitto (MQTT) → FastAPI → PostgreSQL → Next.js + TypeScript (Docker Compose)

---

## Engineering & Honesty Boundaries

- Controlled eccentric imbalance is **labeled as imbalance**, not misrepresented as bearing wear.
- Bearing-defect classification is claimed **only** if backed by a genuinely defective bearing sample or a clearly disclosed validated reference dataset.
- Exact **remaining useful life (RUL)** prediction is explicitly out of scope for a 36-hour hackathon prototype.
- Train/test validation splits strictly by **independent run/session** (never random overlapping windows from the same recording).
