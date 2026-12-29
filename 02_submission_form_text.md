# VibraGuard 2.0 — Makeathon 2027 Submission Form Text (`06 / SUBMISSION`)

> **Anonymity Check:** Double-checked — contains NO team name, member names, emails, phone numbers, college name, or college IDs.

---

## PROJECT TITLE

```text
VibraGuard 2.0: Adaptive RPM-Aware Motor Health Monitoring and Early Anomaly Detection
```

---

## SOLUTION SUMMARY (Paste verbatim — verified under 3,000 characters)

```text
PROBLEM (FaultWatch — FW-02)
Motors, pumps, and fans often degrade quietly until sudden failure causes costly downtime. Small plants cannot afford industrial vibration analysers, while fixed thresholds trigger false alarms whenever motor speed changes.

APPROACH
VibraGuard 2.0 is a low-cost (~INR 1,900-2,500 node BOM, excl. laptop), edge-first monitoring platform evaluating vibration relative to RPM and temperature rather than static limits. Every alert explains which measured signal features deviated from the healthy baseline.

HARDWARE & SAFETY
- ESP32 DevKit V1 edge node with isolated 5V logic and 12V motor power rails.
- ADXL345 triaxial accelerometer bolted rigidly to the bearing housing over SPI (up to 3.2 kHz ODR for harmonics, imbalance, looseness, and impact metrics).
- INMP441 I2S mic for complementary acoustic trend cues beyond accelerometer bandwidth.
- DS18B20 probes for bearing, motor-body, and ambient temperature comparison.
- IR RPM sensor (level-shifted to 3.3V) + optional INA219 current context.
- Guarded 12V DC motor rig with bearing block, L298N PWM speed control (potentiometer sweep), inline emergency cutoff switch, OLED/LED/buzzer alerts, and a captive eccentric-mass fixture for safe imbalance injection.

SOFTWARE & HYBRID ML PIPELINE
- Firmware (Arduino/C++): sequence-numbered burst sampling, interrupt RPM counting, dropped-sample flags, edge threshold alerts, and JSON telemetry over Wi-Fi/USB (works offline locally).
- Signal processing (Python, NumPy, SciPy): DC removal, Hanning FFT, RMS, peak, crest factor, kurtosis, 1x/2x shaft-speed amplitudes, and band energies.
- Hybrid ML (Scikit-learn): (1) Isolation Forest on healthy baselines for unseen anomalies, and (2) Random Forest with run-separated validation (no window leakage) to classify validated states—plus an "unknown / insufficient evidence" gate.
- Dashboard (Streamlit, Plotly, Matplotlib): live waveforms, FFT with 1x/2x markers, RPM/temp trends, anomaly vs. confidence scores, feature-contribution explanations, event log, and an experimental Motor Health Index.

LIVE DEMO & CLAIM BOUNDARY
Built in the 36-hour sprint and demonstrated via repeatable Healthy -> Controlled Imbalance -> Restored Healthy cycles across multiple RPMs, showing live spectral/kurtosis shifts, RPM-aware alerts, explanation cards, and continued local OLED/buzzer monitoring with Wi-Fi off. We label imbalance honestly (not as bearing wear), avoid remaining-useful-life claims, and reserve a wide-band accelerometer upgrade path (e.g., IIS3DWB) for high-frequency bearing-envelope analysis.
```

---

## DOCUMENT OR SLIDES (`OPTIONAL`)

- Optional Google Drive / OneDrive / Docs link (set sharing to **"Anyone with the link can view"**).
- Ready-to-upload anonymous proposal document: [03_VibraGuard_2_0_Proposal_Anonymous.md](file:///C:/Users/AgnideepChow/.gemini/antigravity/scratch/vibraguard-makeathon2027/03_VibraGuard_2_0_Proposal_Anonymous.md)
  - Upload to Google Docs / convert to PDF -> verify zero personal/team/college info -> set **Anyone with the link can view** -> paste URL into `DOCUMENT OR SLIDES`.
