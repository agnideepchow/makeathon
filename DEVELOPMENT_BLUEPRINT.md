# BearingGuard AI — Makeathon 2027 Development Blueprint

**Track:** FAULTWATCH  
**Problem statement:** FW-02 — Early Warning for Motor Bearing Failure  
**Team:** 3 members (ECE + CSE/IT)  
**Compute:** ESP32-S3 edge node + laptop/mini-PC analytics  
**Scope:** Multiple fault classes, edge inference, explainable diagnostics  
**Target:** A repeatable, physically demonstrable prototype completed within a 36-hour build sprint.

---

## 1. Executive decision

Build **BearingGuard AI**, a low-cost, edge-first motor condition-monitoring prototype. It measures vibration, temperature and rotational speed; detects deviations from a healthy baseline; classifies a small set of controlled mechanical conditions; and explains which measured features drove its diagnosis.

### Critical engineering boundary

Do not claim that a short hackathon prototype predicts the exact remaining useful life of a bearing. The defensible deliverable is:

1. Condition monitoring.
2. Anomaly detection against a recorded healthy baseline.
3. Classification of controlled test conditions.
4. A transparent severity/urgency indicator.
5. Evidence-backed diagnostic explanations.

A controlled imbalance is **not** a bearing defect. Label it as imbalance. A bearing-defect class should only be claimed if the team has a genuinely defective bearing or a repeatable bearing-defect dataset and can demonstrate it.

### Architecture decision

Use a **two-tier sensor strategy**:

- **Primary vibration sensor:** ST IIS3DWB wide-bandwidth digital accelerometer, connected over SPI, if the genuine sensor breakout is available and can be validated before the event.
- **Fallback / secondary sensor:** ADXL345 for low-frequency vibration, imbalance, looseness and basic rotational harmonics. Do not market ADXL345-only results as high-frequency rolling-element bearing diagnosis.
- **Optional advanced route:** a piezoelectric/IEPE accelerometer plus suitable signal-conditioning/DAQ, only if the team already has the required interface and has validated it. Do not improvise an IEPE input stage during the 36-hour sprint.

The sensor choice matters. A bearing impact can excite structural resonances in the kHz range. Sampling at 100–400 Hz may capture imbalance and some harmonics, but it cannot substantiate high-frequency bearing-envelope diagnostics. The sample rate, sensor bandwidth, anti-alias filtering and mounting must be treated as one measurement chain.

---

## 2. Product definition and acceptance criteria

### 2.1 User-visible product

A compact monitoring node attached to a motor bearing housing. It reports:

- Machine state: healthy / warning / critical / sensor fault.
- RPM and temperature.
- Vibration RMS, peak, crest factor and kurtosis.
- Dominant spectral peaks and 1×/2× shaft-speed components.
- Anomaly score and predicted class.
- Explanation: top features that changed relative to the baseline.
- Historical trend and event timeline.

### 2.2 Fault classes for the prototype

Implement these classes only if the corresponding physical conditions can be produced and labelled consistently:

| Class | Physical setup | Expected evidence | Claim boundary |
|---|---|---|---|
| Healthy | Aligned motor, sound bearings, rigid mounting | Stable baseline, repeatable spectrum | Baseline condition |
| Imbalance | Small secured eccentric mass on a purpose-built rotor fixture | Strong 1× running-speed component; amplitude changes with RPM | Imbalance, not bearing damage |
| Misalignment | Adjustable coupling/mount fixture, only if safely engineered | Increased 1×/2× components and axial vibration changes | Misalignment-like condition |
| Looseness | Controlled, guarded fixture with repeatable looseness | Harmonics / impacts / non-stationarity | Mechanical looseness |
| Bearing anomaly | Replaceable known-defective bearing or a validated public dataset | Impulsive/high-frequency energy; envelope features where sensor bandwidth permits | Bearing anomaly only if evidence supports it |

**Recommended live demo minimum:** Healthy → controlled imbalance → restore healthy.  
**Stretch goal:** Add a real defective bearing test cartridge.  
**Do not fake bearing damage** by calling an eccentric weight a worn bearing.

### 2.3 Definition of done

- Device streams stable, sequence-numbered sensor windows.
- No silent sample loss during a 10-minute acquisition test.
- RPM is independently measured and displayed.
- Healthy baseline can be captured and saved.
- At least one fault condition is repeatably detected in 5 consecutive trials.
- Dashboard shows raw/derived values and an explanation.
- System continues local acquisition and inference if Wi-Fi is disconnected; buffered summaries are uploaded after reconnection.
- Demo can be reset and repeated in under 2 minutes.

---

## 3. Bill of materials (BOM)

Prices are planning estimates, not quotations. Check the exact breakout-board schematic, voltage levels, sensor authenticity, connector type and datasheet before purchase.

### 3.1 Core electronics

| Item | Qty | Preferred specification | Planning budget (INR) | Priority |
|---|---:|---|---:|---|
| ESP32-S3 DevKit | 1 + 1 spare if affordable | ESP32-S3, preferably 8 MB PSRAM / adequate flash, USB programming | 800–2,400 each | Must |
| Wide-band vibration sensor | 1 | ST IIS3DWB breakout; SPI; verify genuine part and board supply/logic requirements | 3,000–4,500 | Must for advanced bearing claim |
| Low-cost fallback accelerometer | 1 | ADXL345 breakout, SPI-capable | 250–700 | Must as fallback |
| Temperature probe | 2 | DS18B20 waterproof probe or properly mounted contact sensor | 150–450 each | Must |
| RPM sensor | 1 | Hall-effect switch + magnet, or optical reflective sensor | 100–350 | Must |
| Magnet / reflective target | 1 set | Securely mounted, balanced target | 100–250 | Must |
| 4.7 kΩ resistor | 2–3 | DS18B20 pull-up | 10–30 | Must |
| 10 kΩ resistors / divider parts | 1 set | Signal conditioning if required by selected RPM module | 50–100 | As needed |
| Status LEDs + buzzer | 1 set | 3.3 V compatible or transistor driven | 50–150 | Recommended |
| Push button | 2 | Baseline capture / acknowledge | 30–80 | Recommended |
| Perfboard / prototype PCB | 1 | Secure connectors, avoid loose breadboards on motor | 150–400 | Must |
| Jumper wire / JST connectors | 1 set | Locking connectors preferred | 200–500 | Must |
| USB cable | 2 | Data-capable, short | 150–300 | Must |
| Enclosure | 1 | Electronics enclosure, strain relief | 250–600 | Recommended |
| 5 V regulated supply | 1 | Quality isolated USB/5 V supply for electronics | 300–700 | Must |

### 3.2 Mechanical test rig

| Item | Qty | Preferred specification | Planning budget (INR) | Priority |
|---|---:|---|---:|---|
| Motor | 1 | Low-voltage DC motor or enclosed low-power AC motor; choose based on safe test rig | 500–2,000 | Must |
| Spare motor / bearing cartridge | 1 | Matching motor or replaceable bearing assembly | 500–2,000 | Recommended |
| Motor driver | 1 | Rated above motor stall current; PWM speed control | 250–800 | If DC motor |
| Motor power supply | 1 | Current-limited supply appropriate to motor | 500–1,500 | Must |
| Shaft coupling | 1 | Flexible coupling matched to shaft diameters | 200–600 | If separate shaft/bearing |
| Bearing blocks / pillow blocks | 2 | Matched and rigidly mounted | 400–1,200 | Recommended |
| Base plate | 1 | Aluminium / thick plywood / steel plate | 300–900 | Must |
| Adjustable mounting slots | 1 set | For alignment and repeatable setup | 150–400 | Recommended |
| Guard | 1 | Transparent polycarbonate cover around rotating parts | 300–800 | Must |
| Fasteners / spacers | 1 set | Lock nuts, washers, thread locker | 150–350 | Must |
| Eccentric test mass | 1 | Small, captive, mechanically secured imbalance element | 50–150 | Recommended |
| Emergency power cut-off | 1 | Inline switch / accessible disconnect | 100–250 | Must |

### 3.3 Optional items

- Digital MEMS microphone (I²S) for acoustic trend experiments; not a substitute for a calibrated vibration sensor.
- Current sensor for motor load context. For mains AC, use an appropriately isolated, rated current transducer. Do not connect mains to a hobby MCU board.
- Second accelerometer for axial/radial comparison.
- Small OLED display for standalone status.
- Raspberry Pi only if the laptop is not available. A laptop/mini-PC is already selected, so avoid adding another computer.

### 3.4 Budget

- **Minimum reliable demo with ADXL345:** approximately ₹4,000–₹8,000, depending on motor and mechanical parts.
- **Advanced demo with IIS3DWB:** approximately ₹7,000–₹13,000.
- **With upgraded industrial accelerometer / DAQ:** can rise substantially; buy only if the team can validate it before the event.

Keep 20% contingency for damaged boards, connectors, replacement motor parts and transport.

### 3.5 Procurement gates

Before ordering:
1. Confirm IIS3DWB breakout is genuine and exposes SPI pins.
2. Confirm the board accepts the intended supply voltage and has correct 3.3 V logic compatibility.
3. Confirm ESP32-S3 board has sufficient PSRAM/flash and accessible SPI pins.
4. Confirm motor current and driver stall-current rating.
5. Confirm the mechanical shaft, coupling and bearing dimensions match.
6. Buy a spare accelerometer and spare ESP32 board if budget permits.

---

## 4. Circuit and wiring design

### 4.1 Pin assignment

Use the ESP32-S3 GPIO matrix to assign peripherals. The following is a proposed pin map; check the exact DevKit board schematic because some GPIOs may be used by onboard flash, PSRAM, USB or other board functions.

| Function | ESP32-S3 GPIO | Notes |
|---|---:|---|
| SPI SCLK | GPIO12 | IIS3DWB / ADXL345 clock |
| SPI MOSI | GPIO11 | Controller-to-sensor |
| SPI MISO | GPIO13 | Sensor-to-controller |
| IIS3DWB CS | GPIO10 | Dedicated chip select |
| ADXL345 CS | GPIO9 | Optional second SPI device |
| DS18B20 DATA | GPIO4 | 4.7 kΩ pull-up to 3.3 V |
| Hall RPM input | GPIO5 | Use interrupt / PCNT where supported |
| Status LED | GPIO6 | Series resistor |
| Buzzer driver | GPIO7 | Use transistor if buzzer current exceeds GPIO capability |
| Baseline button | GPIO15 | Pull-up / debounce |
| Acknowledge button | GPIO16 | Pull-up / debounce |
| I²C SDA (optional) | GPIO17 | Only for optional peripherals |
| I²C SCL (optional) | GPIO18 | Only for optional peripherals |

Avoid boot-strapping pins and board-reserved pins after checking the selected DevKit schematic. The pin map is not universal across all ESP32-S3 boards.

### 4.2 IIS3DWB / ADXL345 SPI connections

| Sensor pin | ESP32-S3 |
|---|---|
| VDD / VCC | 3.3 V, only if breakout supports it |
| GND | GND |
| SCLK | GPIO12 |
| SDI / MOSI | GPIO11 |
| SDO / MISO | GPIO13 |
| CS | GPIO10 for IIS3DWB; GPIO9 for ADXL345 |
| INT1 / DRDY | GPIO8 (optional interrupt) |

Use SPI, not a low-speed I²C polling loop, for the high-rate vibration path. Configure the sensor's data-ready interrupt and use burst reads. Validate sustained sample throughput before model training.

### 4.3 DS18B20 wiring

- VDD → 3.3 V.
- GND → GND.
- DATA → GPIO4.
- 4.7 kΩ pull-up from DATA to 3.3 V.
- Attach probe firmly to the bearing housing with repeatable thermal contact.
- Use a second probe for ambient / motor-body comparison if available.

DS18B20 is suitable for slow thermal trend monitoring, not rapid bearing temperature transients.

### 4.4 RPM sensor

**Hall option:**
- Hall VCC → correct module supply.
- Hall GND → common GND.
- Hall OUT → GPIO5.
- If the module output is open-collector, use a 3.3 V pull-up.
- If module output is 5 V push-pull, level shift before ESP32 input.

Attach one small magnet to a balanced, secured rotating target. Use one pulse per revolution initially. Compute:

`RPM = 60 × pulse_count / (pulses_per_revolution × interval_seconds)`

Use a hardware pulse counter or interrupt with a short ISR. Do not do floating-point calculations inside the ISR.

### 4.5 Power and grounding

- Power motor from its own correctly rated supply.
- Power ESP32 and sensors from a clean regulated supply.
- Share signal ground only where the motor driver/sensor topology requires it; keep motor-current return paths away from sensor ground.
- Add local decoupling near sensor breakout.
- Keep SPI wires short and away from motor leads.
- Use twisted pair / shielded cable for remote sensor leads where practical.
- Do not power the motor from the ESP32 board.
- Do not connect mains voltage to the prototype PCB.
- Add fuse/current limit and accessible emergency disconnect.

### 4.6 Block diagram

```text
                    +--------------------------+
                    |       MOTOR TEST RIG     |
                    |  motor + coupling + load |
                    +------------+-------------+
                                 |
              +------------------+------------------+
              |                  |                  |
        Vibration sensor    Temperature probe    Hall RPM
        IIS3DWB / ADXL345       DS18B20           sensor
              | SPI               | 1-Wire          | GPIO/PCNT
              +------------------+------------------+
                                 |
                         +-------v-------+
                         |   ESP32-S3    |
                         | DMA/buffers   |
                         | features      |
                         | edge model    |
                         +-------+-------+
                                 |
                         Wi-Fi / MQTT
                                 |
                     +-----------v-----------+
                     | Laptop / mini-PC     |
                     | MQTT broker          |
                     | FastAPI backend      |
                     | ML inference/training|
                     | PostgreSQL           |
                     | Next.js dashboard    |
                     +---------------------+
```

---

## 5. Mechanical design

### 5.1 Layout

Build a compact, rigid base plate with:
- Motor mount with slotted adjustment.
- Bearing block / replaceable bearing housing.
- Sensor mounting boss close to the bearing outer race.
- RPM target and sensor bracket.
- Guard covering coupling, shaft, eccentric mass and rotating components.
- Electronics enclosure physically separated from motor vibration and heat.

### 5.2 Sensor mounting rules

- Mount accelerometer on the bearing housing, not on a thin plastic cover or loose guard.
- Prefer a threaded stud or rigid flat mounting pad. For the hackathon, a rigid bolted bracket is preferable to soft foam tape.
- Mark axes: X radial, Y radial/tangential, Z axial.
- Keep orientation and location identical between baseline and fault runs.
- Record sensor serial / location / orientation in the database.
- Do not move the sensor after baseline capture unless baseline is recaptured.

### 5.3 Fault injection

**Imbalance:** Use a captive, small eccentric mass on a dedicated rotor disk or test fixture. Never add loose nuts, tape or improvised weights to a spinning shaft. Guard the entire assembly and test at low speed first.

**Misalignment:** Use an adjustable motor mount and flexible coupling. Make small, controlled offsets and record the physical setting.

**Looseness:** Only use a purpose-designed fixture with captive fasteners and guard. Do not loosen a live motor mount in an uncontrolled way.

**Bearing anomaly:** Use a known defective bearing in a replaceable cartridge, or clearly mark this as dataset-only if no safe physical defect sample is available.

### 5.4 Safety checklist

- Low-voltage motor preferred.
- Transparent guard installed before powered tests.
- No hands, hair, lanyards or loose clothing near rotating components.
- Eccentric mass positively retained and mechanically checked.
- Emergency power disconnect accessible to operator.
- Test at low RPM first, then increase gradually.
- Stop immediately on excessive noise, unexpected movement, loose fasteners or heating.
- Never run a deliberately damaged bearing at high speed.
- One designated operator controls power during demo.

---

## 6. Firmware architecture

### 6.1 Firmware stack

- ESP-IDF (recommended) or Arduino framework only if the team is materially faster with it.
- C/C++.
- FreeRTOS tasks.
- SPI sensor driver.
- Hardware timer / sensor data-ready interrupt.
- Ring buffers / DMA where supported.
- MQTT client.
- NVS for device identity and configuration.
- OTA is optional; do not spend hackathon time on it.

### 6.2 Firmware tasks

| Task | Responsibility | Priority |
|---|---|---|
| Sensor acquisition | Read accelerometer at configured ODR, timestamp and sequence samples | Highest |
| RPM capture | Count pulses and calculate RPM outside ISR | High |
| Temperature polling | Read DS18B20 at a sensible interval (e.g. 1–2 s) | Low |
| Window processing | Compute basic time-domain features and data-quality flags | High |
| Edge inference | Run compact anomaly model / threshold logic | Medium |
| MQTT publisher | Publish feature summaries and event packets | Medium |
| Connectivity manager | Reconnect, queue, publish device health | Medium |
| Button / status | Baseline capture and local status indication | Low |

### 6.3 Acquisition requirements

- Select sample rate based on sensor bandwidth and target fault frequencies.
- For IIS3DWB, begin with a validated high-rate setting supported by the device and firmware; verify actual sensor ODR, data-ready rate and sample continuity.
- For ADXL345, use the highest stable supported ODR and SPI. Treat it as a low-frequency / imbalance sensor, not a substitute for a high-bandwidth bearing sensor.
- Use sensor FIFO if supported and appropriate.
- Use data-ready interrupts to avoid irregular polling.
- Maintain a monotonically increasing sample sequence number.
- Record configured ODR, actual window sample count and acquisition duration.
- Detect missed samples; never silently interpolate and pretend the data was measured.
- Use a monotonic clock for interval timing. Store wall-clock timestamps separately.

### 6.4 Feature windows

Recommended starting configuration:
- 1.0–2.0 second windows for time-domain and broad spectral features.
- 50% overlap for dashboard responsiveness.
- 2,048 or 4,096 samples where the chosen sample rate and RAM permit.
- Hanning window before FFT.
- Remove mean / DC offset.
- Store raw waveforms only for selected diagnostic windows; store features continuously.

Tune window length after checking RPM, sample rate and frequency resolution. FFT bin width is `sample_rate / N`; it is not a magic AI setting.

### 6.5 MQTT topics

```text
bearingguard/v1/{device_id}/telemetry
bearingguard/v1/{device_id}/features
bearingguard/v1/{device_id}/diagnosis
bearingguard/v1/{device_id}/status
bearingguard/v1/{device_id}/command
bearingguard/v1/{device_id}/ack
```

Use MQTT QoS 1 for important summaries/events. Do not stream every raw sample as an individual MQTT message. Batch samples into binary or compressed diagnostic windows only when requested.

### 6.6 Example feature payload

```json
{
  "schema_version": "1.0",
  "device_id": "BG-001",
  "boot_id": "boot-uuid",
  "sequence": 1842,
  "captured_at": "2027-01-19T10:15:30.250Z",
  "sample_rate_hz": 6400,
  "sample_count": 12800,
  "rpm": 1478.2,
  "temperature_c": 42.6,
  "vibration": {
    "x_rms_g": 0.041,
    "y_rms_g": 0.038,
    "z_rms_g": 0.019,
    "peak_g": 0.18,
    "crest_factor": 4.1,
    "kurtosis": 4.8,
    "dominant_frequency_hz": 24.7
  },
  "quality": {
    "dropped_samples": 0,
    "sensor_status": "ok",
    "mount_profile": "bearing_housing_radial"
  }
}
```

This is an example schema, not actual measured output. Units and sample rate must match the actual sensor configuration.

---

## 7. Machine-learning pipeline

### 7.1 Strategy: hybrid, not AI theatre

Use deterministic signal processing plus ML:
1. Data-quality checks.
2. RPM-aware signal features.
3. Healthy-baseline anomaly detection.
4. Supervised fault classifier where enough labelled examples exist.
5. Explainability output.
6. Confidence / uncertainty gate.

A model must be allowed to say **unknown / insufficient evidence**. Do not force every sample into a fault class.

### 7.2 Data acquisition protocol

For each condition:
- Capture at least 5–10 independent runs initially.
- Vary RPM across at least 3 operating points if the motor permits.
- Record the physical condition and test configuration.
- Keep train/test splits separated by run/session, not random adjacent windows. Randomly splitting overlapping windows leaks nearly identical data into both sets.
- Capture healthy runs before and after fault runs.
- Record motor speed, sensor mounting, supply voltage and load condition.
- Repeat a run to test reproducibility.

### 7.3 Feature engineering

**Time domain**
- Mean, standard deviation, RMS.
- Peak-to-peak.
- Crest factor.
- Skewness and kurtosis.
- Shape factor / impulse factor if useful.

**Frequency domain**
- FFT peak frequencies and amplitudes.
- Band energy.
- 1× and 2× rotational frequency amplitude.
- Harmonic ratios.
- Spectral centroid / flatness where meaningful.

**Bearing-specific (advanced sensor required)**
- High-frequency band energy.
- Envelope demodulation.
- Envelope spectrum peaks.
- Bearing characteristic frequencies only when bearing geometry (rolling element count, ball diameter, pitch diameter, contact angle) is known.

**Context**
- RPM.
- Temperature.
- Load state if available.
- Sensor location and orientation.

### 7.4 Models

**Model A — Healthy anomaly detector**
- Isolation Forest or robust statistical baseline.
- Train primarily on healthy data.
- Output anomaly score, not a false probability of failure.
- Establish threshold using held-out healthy runs and controlled fault runs.

**Model B — Fault classifier**
- Random Forest / Gradient Boosting as first choice.
- Classes: healthy, imbalance, misalignment, looseness, bearing anomaly (only if evidence exists).
- Use class weighting if classes are imbalanced.
- Report per-class precision, recall, F1 and confusion matrix.
- Keep “unknown” when confidence is low or inputs are out of distribution.

**Edge model**
- Deploy a compact feature-based model or fixed anomaly thresholds to ESP32-S3.
- Keep complex envelope analysis / model training on laptop.
- If time allows, export a small model to C/C++ or TensorFlow Lite Micro.
- The edge node should still detect basic abnormal vibration without the laptop/network.

### 7.5 Explainability

For tree models:
- Use feature importance for global explanation.
- Use SHAP or per-sample contribution approximation on the laptop for local explanation.
- Show the top 3 contributing features, their current value and healthy baseline range.
- Do not say a feature “caused” the fault; say it contributed to the model decision.

Example:
```json
{
  "predicted_class": "imbalance",
  "confidence": 0.91,
  "anomaly_score": 0.87,
  "explanation": [
    {"feature": "1x_amplitude", "current": 0.12, "baseline_median": 0.03, "direction": "increased"},
    {"feature": "radial_rms", "current": 0.08, "baseline_median": 0.02, "direction": "increased"},
    {"feature": "rpm", "current": 1480, "baseline_median": 1475, "direction": "stable"}
  ],
  "limitations": ["Diagnosis applies to tested speed/load range"]
}
```

### 7.6 Evaluation and honest claims

Minimum evaluation:
- Confusion matrix.
- Per-class precision / recall / F1.
- False alarm rate on held-out healthy sessions.
- Detection latency.
- Repeated-run consistency.
- Sensor dropout / sample-loss rate.

Do not publish a single “99% accuracy” number based on overlapping windows from the same recording. It is not credible.

---

## 8. Laptop / mini-PC backend architecture

### 8.1 Services

```text
ESP32-S3
  └── MQTT
       └── Mosquitto broker
            ├── FastAPI ingestion worker
            ├── Feature / inference service
            └── Event processor
                  └── PostgreSQL
                       └── Next.js dashboard
```

Use Docker Compose for a reproducible local stack. No cloud dependency is required for the demo.

### 8.2 Suggested repository layout

```text
bearingguard/
├── firmware/
│   ├── main/
│   ├── components/
│   │   ├── vibration_sensor/
│   │   ├── rpm_sensor/
│   │   ├── temperature_sensor/
│   │   ├── feature_extractor/
│   │   ├── edge_inference/
│   │   └── mqtt_transport/
│   └── sdkconfig.defaults
├── backend/
│   ├── app/
│   │   ├── api/
│   │   ├── mqtt/
│   │   ├── services/
│   │   ├── models/
│   │   ├── schemas/
│   │   └── db/
│   ├── migrations/
│   └── tests/
├── ml/
│   ├── data/
│   ├── notebooks/
│   ├── src/
│   ├── models/
│   ├── evaluation/
│   └── model_card.md
├── frontend/
│   ├── app/
│   ├── components/
│   └── lib/
├── infra/
│   ├── docker-compose.yml
│   └── mosquitto/
├── mechanical/
│   ├── drawings/
│   ├── bom/
│   └── safety-checklist.md
├── docs/
│   ├── wiring.md
│   ├── test-protocol.md
│   └── demo-script.md
└── README.md
```

### 8.3 Suggested stack

- MQTT: Eclipse Mosquitto.
- Backend: Python 3.12+ / FastAPI / Pydantic.
- Data processing: NumPy / SciPy.
- ML: scikit-learn; SHAP only if time permits.
- Database: PostgreSQL.
- Frontend: Next.js + TypeScript.
- Charts: ECharts or Plotly.
- Packaging: Docker Compose.
- Tests: pytest, frontend component tests, firmware host-side tests where practical.

Do not introduce Kubernetes, microservices sprawl, cloud auth or multi-tenancy in a 36-hour hackathon.

---

## 9. PostgreSQL database schema

Use relational tables for device metadata, test runs, features, diagnoses and events. Store high-volume raw waveform files outside the relational row (local filesystem/object storage) and keep a URI plus metadata in PostgreSQL.

### 9.1 Entity relationship overview

```text
devices 1---N sensor_mounts
devices 1---N test_runs
test_runs 1---N feature_windows
feature_windows 1---0..1 diagnoses
devices 1---N device_events
models 1---N diagnoses
test_runs 1---N waveform_artifacts
```

### 9.2 SQL schema

```sql
CREATE EXTENSION IF NOT EXISTS pgcrypto;

CREATE TABLE devices (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    device_code TEXT NOT NULL UNIQUE,
    name TEXT NOT NULL,
    hardware_revision TEXT,
    firmware_version TEXT,
    status TEXT NOT NULL DEFAULT 'offline'
      CHECK (status IN ('online','offline','maintenance','fault')),
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    last_seen_at TIMESTAMPTZ
);

CREATE TABLE sensor_mounts (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    device_id UUID NOT NULL REFERENCES devices(id),
    sensor_model TEXT NOT NULL,
    sensor_serial TEXT,
    mounting_location TEXT NOT NULL,
    axis_orientation JSONB NOT NULL DEFAULT '{}'::jsonb,
    configured_odr_hz INTEGER,
    bandwidth_hz NUMERIC,
    calibration JSONB NOT NULL DEFAULT '{}'::jsonb,
    valid_from TIMESTAMPTZ NOT NULL DEFAULT now(),
    valid_to TIMESTAMPTZ
);

CREATE TABLE test_runs (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    device_id UUID NOT NULL REFERENCES devices(id),
    run_code TEXT NOT NULL UNIQUE,
    condition_label TEXT NOT NULL
      CHECK (condition_label IN
        ('healthy','imbalance','misalignment','looseness',
         'bearing_anomaly','unknown')),
    condition_notes TEXT,
    operator_label TEXT,
    rpm_target NUMERIC,
    load_label TEXT,
    sensor_mount_id UUID REFERENCES sensor_mounts(id),
    started_at TIMESTAMPTZ NOT NULL,
    ended_at TIMESTAMPTZ,
    metadata JSONB NOT NULL DEFAULT '{}'::jsonb
);

CREATE TABLE feature_windows (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    device_id UUID NOT NULL REFERENCES devices(id),
    test_run_id UUID REFERENCES test_runs(id),
    boot_id UUID NOT NULL,
    sequence_no BIGINT NOT NULL,
    captured_at TIMESTAMPTZ NOT NULL,
    sample_rate_hz INTEGER NOT NULL,
    sample_count INTEGER NOT NULL,
    dropped_samples INTEGER NOT NULL DEFAULT 0,
    rpm NUMERIC,
    temperature_c NUMERIC,
    x_rms_g NUMERIC,
    y_rms_g NUMERIC,
    z_rms_g NUMERIC,
    peak_g NUMERIC,
    crest_factor NUMERIC,
    kurtosis NUMERIC,
    dominant_frequency_hz NUMERIC,
    spectral_features JSONB NOT NULL DEFAULT '{}'::jsonb,
    quality JSONB NOT NULL DEFAULT '{}'::jsonb,
    UNIQUE (device_id, boot_id, sequence_no)
);

CREATE INDEX idx_feature_windows_device_time
    ON feature_windows(device_id, captured_at DESC);
CREATE INDEX idx_feature_windows_run
    ON feature_windows(test_run_id, captured_at);

CREATE TABLE ml_models (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    model_name TEXT NOT NULL,
    model_version TEXT NOT NULL,
    model_type TEXT NOT NULL,
    artifact_uri TEXT NOT NULL,
    feature_schema_version TEXT NOT NULL,
    training_dataset_version TEXT,
    metrics JSONB NOT NULL DEFAULT '{}'::jsonb,
    active BOOLEAN NOT NULL DEFAULT false,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(model_name, model_version)
);

CREATE TABLE diagnoses (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    feature_window_id BIGINT NOT NULL UNIQUE
      REFERENCES feature_windows(id),
    model_id UUID REFERENCES ml_models(id),
    predicted_class TEXT NOT NULL,
    confidence NUMERIC,
    anomaly_score NUMERIC,
    severity TEXT NOT NULL
      CHECK (severity IN ('normal','warning','critical','unknown')),
    explanation JSONB NOT NULL DEFAULT '[]'::jsonb,
    limitations JSONB NOT NULL DEFAULT '[]'::jsonb,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE device_events (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    device_id UUID NOT NULL REFERENCES devices(id),
    test_run_id UUID REFERENCES test_runs(id),
    event_type TEXT NOT NULL,
    severity TEXT NOT NULL
      CHECK (severity IN ('info','warning','critical')),
    message TEXT NOT NULL,
    payload JSONB NOT NULL DEFAULT '{}'::jsonb,
    occurred_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    acknowledged_at TIMESTAMPTZ
);

CREATE TABLE waveform_artifacts (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    device_id UUID NOT NULL REFERENCES devices(id),
    test_run_id UUID REFERENCES test_runs(id),
    feature_window_id BIGINT REFERENCES feature_windows(id),
    storage_uri TEXT NOT NULL,
    format TEXT NOT NULL,
    sample_rate_hz INTEGER NOT NULL,
    sample_count INTEGER NOT NULL,
    checksum_sha256 TEXT,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

For a hackathon, ordinary PostgreSQL tables are sufficient. Add TimescaleDB only if the team already knows it and the environment is ready. Do not make the project dependent on an extension installation.

### 9.3 Data retention

- Feature windows: retain all for the demo.
- Raw waveform: save selected healthy/fault examples and diagnostic captures.
- Device events and diagnoses: retain all.
- Never overwrite training data silently; version datasets and models.

---

## 10. API and MQTT contracts

### 10.1 REST API

Base path: `/api/v1`

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/health` | Backend health |
| GET | `/devices` | List devices |
| POST | `/devices` | Register device |
| GET | `/devices/{device_id}` | Device detail |
| GET | `/devices/{device_id}/latest` | Latest telemetry / diagnosis |
| GET | `/devices/{device_id}/features` | Feature history |
| GET | `/devices/{device_id}/events` | Event history |
| POST | `/devices/{device_id}/baseline` | Start baseline capture |
| POST | `/test-runs` | Create labelled test run |
| PATCH | `/test-runs/{run_id}` | End/update test run |
| GET | `/test-runs/{run_id}` | Run details |
| GET | `/test-runs/{run_id}/metrics` | Run summary |
| POST | `/diagnostics/analyze` | Analyze uploaded feature window |
| GET | `/models` | List models |
| POST | `/models/{model_id}/activate` | Activate validated model |
| POST | `/devices/{device_id}/commands` | Queue supported device command |

### 10.2 Example diagnosis response

```json
{
  "device_id": "BG-001",
  "captured_at": "2027-01-19T10:15:30.250Z",
  "state": "warning",
  "predicted_class": "imbalance",
  "confidence": 0.91,
  "anomaly_score": 0.87,
  "top_contributors": [
    {
      "feature": "one_x_amplitude",
      "current_value": 0.12,
      "baseline_value": 0.03,
      "unit": "g"
    }
  ],
  "recommended_action": "Inspect rotor balance and mounting after safe shutdown.",
  "model_version": "bg-classifier-0.3.0",
  "limitations": ["Validated only over tested RPM range."]
}
```

All example values are illustrative.

### 10.3 API rules

- Validate all payloads with Pydantic.
- Require schema version and device identity.
- Enforce unique `(device_id, boot_id, sequence_no)`.
- Reject impossible sample rates, negative sample counts and malformed timestamps.
- Store sensor quality flags.
- Use idempotent ingestion.
- Keep device commands on an allowlist.
- Never expose arbitrary shell or firmware commands through the API.

### 10.4 MQTT security

For the demo, bind broker to the local network only, use a unique username/password per device, and restrict topic ACLs. Do not expose an unauthenticated broker to the public internet. TLS is preferred if the LAN setup supports it without jeopardising demo reliability.

---

## 11. Dashboard modules

### 11.1 Overview

- Device online/offline.
- Health state.
- Latest RPM and temperature.
- Current vibration RMS.
- Last diagnosis and timestamp.
- Active alerts.

### 11.2 Live monitor

- Time-series vibration RMS.
- Temperature trend.
- RPM trend.
- Sensor quality / dropped sample indicator.
- Start/stop recording and baseline capture.

### 11.3 Signal laboratory

- Raw waveform plot.
- FFT amplitude spectrum.
- Mark 1× and 2× shaft-speed frequencies.
- Compare healthy vs fault window.
- Show sample rate, window length and frequency resolution.
- If high-frequency sensor is unavailable, visibly label the available frequency range.

### 11.4 AI diagnostics

- Predicted class.
- Confidence and anomaly score as separate concepts.
- Severity.
- Top feature contributors.
- Healthy baseline comparison.
- Recommended safe inspection action.
- “Unknown / insufficient evidence” state.

### 11.5 Test-run manager

- Create a run and label physical condition.
- Record RPM target and mechanical configuration.
- Start/stop data capture.
- Compare runs.

### 11.6 Reports

- Run summary.
- Confusion matrix and model metrics.
- Fault event timeline.
- Export CSV / PDF if time permits.

**Visual design:** dark industrial control-room interface, large status typography, restrained accent colours, readable charts and a clear distinction between measured values and AI interpretation.

---

## 12. Integration and acceptance tests

### 12.1 Hardware tests

| ID | Test | Pass condition |
|---|---|---|
| HW-01 | Sensor identity / register read | Correct device ID, no bus errors |
| HW-02 | Stationary noise capture | Stable baseline, no saturation |
| HW-03 | Acquisition timing | Actual sample count and duration within 1% of target |
| HW-04 | Sample loss | Zero unexplained dropped samples over 10 min |
| HW-05 | Temperature | Plausible reading and repeatable contact |
| HW-06 | RPM | Within 2% of independent tachometer/reference |
| HW-07 | Power separation | Motor start does not reset ESP32 or corrupt readings |
| HW-08 | Guard / emergency stop | Guard fitted and stop accessible before all powered tests |

### 12.2 Firmware tests

- Sensor initialization failure is reported as a sensor fault.
- Data-ready interrupt does not perform blocking SPI or network operations.
- Ring buffer overflow increments a visible counter.
- Sequence number increases monotonically.
- Wi-Fi loss does not stop acquisition.
- Reconnect uploads buffered summaries without duplicates.
- Device boot ID changes after reboot.
- Temperature polling does not block vibration acquisition.

### 12.3 ML tests

- Train/test split is by independent run/session.
- No overlapping windows from the same recording leak across train and test.
- Held-out healthy runs have an acceptable false alarm rate.
- Each claimed fault class has independent test runs.
- Low-confidence and out-of-distribution input returns unknown.
- Model artifact records feature schema and training dataset version.
- Inference latency meets the dashboard update requirement.

### 12.4 End-to-end tests

1. Power on motor and node.
2. Confirm device appears online.
3. Capture healthy baseline.
4. Create a labelled test run.
5. Apply controlled fault with guard installed.
6. Verify sensor samples, feature windows and diagnosis arrive.
7. Verify dashboard updates within 2 seconds after feature-window publication.
8. Disconnect Wi-Fi; verify local acquisition continues.
9. Restore Wi-Fi; verify reconnection and no duplicate records.
10. Stop motor and inspect event/report history.

### 12.5 Demo rehearsal gate

Complete at least five consecutive healthy → fault → healthy cycles. If one cycle fails, identify why before the judging demo. Keep a pre-recorded dataset and replay mode as a backup, but disclose when data is replayed rather than live.

---

## 13. Three-person team allocation

| Member | Primary ownership | Secondary responsibility |
|---|---|---|
| Member A — ECE / embedded | Sensor circuit, ESP32 firmware, acquisition timing, RPM and temperature | Hardware validation and wiring documentation |
| Member B — AI/ML | Data capture protocol, signal processing, feature extraction, models, evaluation, explainability | Diagnosis API |
| Member C — CSE/IT + mechanical integration | Mechanical rig, backend, MQTT, PostgreSQL, Next.js dashboard, Docker | Demo integration and presentation |

This allocation is aggressive. Member C should not attempt to build a complex mechanical rig and a full dashboard alone. Keep the mechanical fixture simple and have Member A assist with physical assembly.

### Integration rule

Define the MQTT JSON schema and database/API contract in the first hour. Each workstream must produce against that contract. Do not wait until hour 24 to connect everything.

---

## 14. 36-hour execution plan

### Pre-event preparation (strongly recommended)

Because hardware can be procured before the event, arrive with:
- Motor and test rig mechanically assembled.
- Sensor drivers tested.
- ESP32 able to stream sample windows.
- MQTT broker and dashboard skeleton running.
- Python feature extraction script working.
- A small labelled dataset collected.
- Spare board, sensor, wires, motor driver and power supply.
- A known-good firmware binary and local dataset backup.

The event should be integration, validation and refinement—not first-time soldering.

### Event schedule

| Time | Member A | Member B | Member C | Exit gate |
|---|---|---|---|---|
| 0–2 h | Verify sensor and ESP32 | Verify dataset and feature script | Start broker, DB, dashboard | All components communicate |
| 2–5 h | Stable sensor acquisition | Capture healthy baseline | Device registration and live charts | Healthy data visible end-to-end |
| 5–9 h | RPM/temp integration | Capture controlled imbalance runs | Test-run UI and persistence | Labelled runs saved |
| 9–14 h | Firmware buffering / quality flags | FFT/features + anomaly model | Diagnosis API + dashboard states | First fault detection |
| 14–19 h | Edge thresholds / compact inference | Classifier and evaluation | Explainability UI / history | End-to-end diagnosis |
| 19–24 h | Hardware reliability and repeatability | Validate held-out runs | Alerts, reports, offline handling | Five repeatable test cycles |
| 24–29 h | Fix sensor / timing issues | Tune thresholds and document limits | UI polish and demo controls | Stable demo candidate |
| 29–33 h | Final wiring and safety inspection | Metrics and confusion matrix | Rehearsal and slides | No critical failure |
| 33–36 h | Operate live rig | Explain signal/ML | Explain product/architecture | Final presentation |

### Mandatory cut line

At hour 18, if bearing-specific diagnosis is not defensible:
- Keep healthy vs imbalance detection.
- Keep anomaly detection and explainable signal features.
- Remove “bearing wear prediction” from the live claims.
- Present bearing fault support as a validated next step, not a completed feature.

At hour 24, freeze features. No new hardware, model family or dashboard module after this point unless fixing a blocker.

---

## 15. Presentation narrative (3–4 minutes)

1. **Problem:** Unexpected motor failure causes downtime; smaller operators need affordable monitoring.
2. **Physical system:** Show the sensor mounted rigidly on the bearing housing and explain the test rig.
3. **Healthy baseline:** Start motor and show stable readings.
4. **Fault injection:** Introduce the secured imbalance fixture.
5. **Detection:** Show waveform / spectrum change and anomaly score.
6. **Explanation:** Show which measured features changed and why the model classified the condition.
7. **Edge resilience:** Briefly disconnect Wi-Fi and show local monitoring continues.
8. **Impact:** Explain how the node could be replicated across pumps, fans and small industrial motors.
9. **Honest limitation:** State exactly which fault classes and RPM range were tested, and do not claim remaining-life prediction.

### Suggested one-line pitch

**“BearingGuard AI turns low-cost sensors into an explainable, edge-first early-warning system for rotating machinery—showing not only that a motor is abnormal, but which measured vibration characteristics changed.”**

---

## 16. Risks and mitigations

| Risk | Impact | Mitigation |
|---|---|---|
| Wrong accelerometer / insufficient bandwidth | False bearing diagnosis | Use IIS3DWB or validated high-bandwidth chain; otherwise restrict claims to low-frequency faults |
| Sensor mounted inconsistently | Dataset becomes unusable | Rigid fixed mount; document orientation |
| Sample timing jitter / loss | Distorted FFT and ML features | Data-ready interrupt, FIFO/DMA where available, sequence counters |
| Motor electrical noise | MCU resets / corrupt data | Separate motor supply, grounding discipline, decoupling |
| Too little labelled data | Overfit classifier | Start with healthy anomaly detection; independent repeated runs |
| Fault classes overlap | Confusing predictions | Show unknown state; simplify class list |
| Unsafe eccentric mass | Injury / hardware damage | Captive mass, low speed, full guard, emergency stop |
| Wi-Fi outage | Dashboard freezes | Local inference and local queue; reconnect safely |
| Scope creep | Incomplete demo | Freeze features at hour 24 |

---

## 17. Development order and implementation tickets

### P0 — Must work
- [ ] Motor rig rotates safely with guard.
- [ ] Accelerometer acquisition with known ODR.
- [ ] RPM measurement.
- [ ] Temperature reading.
- [ ] Sequence number and sample-loss counter.
- [ ] MQTT feature publication.
- [ ] PostgreSQL persistence.
- [ ] Live dashboard.
- [ ] Healthy baseline capture.
- [ ] Repeatable imbalance detection.
- [ ] Diagnosis explanation.
- [ ] Five successful demo rehearsals.

### P1 — Strong differentiators
- [ ] IIS3DWB high-frequency capture validated.
- [ ] Envelope analysis for a known bearing geometry.
- [ ] Edge anomaly model.
- [ ] Offline buffering and replay.
- [ ] Misalignment / looseness fixture.
- [ ] Model evaluation dashboard.

### P2 — Defer
- [ ] Exact remaining useful life estimation.
- [ ] Cloud deployment / multi-tenant SaaS.
- [ ] Mobile app.
- [ ] User roles and billing.
- [ ] Fleet management.
- [ ] Complex generative-AI assistant.

---

## 18. Final technical decisions

| Area | Final decision |
|---|---|
| Track | FAULTWATCH |
| Problem | FW-02 Early Warning for Motor Bearing Failure |
| Project | BearingGuard AI |
| Team | 3 members |
| MCU | ESP32-S3 |
| Primary accelerometer | IIS3DWB breakout, subject to validation |
| Fallback accelerometer | ADXL345; low-frequency diagnostics only |
| Temperature | DS18B20 |
| RPM | Hall-effect or optical sensor |
| Edge | Acquisition, quality checks, features, simple anomaly logic |
| Host analytics | Python, SciPy, scikit-learn |
| Transport | MQTT |
| Backend | FastAPI |
| Database | PostgreSQL |
| Frontend | Next.js + TypeScript |
| Mechanical | Guarded low-voltage motor rig with controlled fault fixture |
| Demo minimum | Healthy → imbalance → healthy |
| Advanced target | Multiple validated classes + high-frequency bearing analysis |
| Explicit non-claim | Exact remaining useful life prediction |

---

## 19. Reference documentation

Use primary documentation and verify the exact module revision before wiring or configuring acquisition.

- Analog Devices, *An Introduction to MEMS Vibration Monitoring*: https://www.analog.com/en/resources/analog-dialogue/articles/intro-to-mems-vibration-monitoring.html
- Espressif, ESP32-S3 datasheet: https://documentation.espressif.com/esp32_s3_datasheet_en.pdf
- Espressif, ESP-IDF ESP32-S3 I²S driver: https://docs.espressif.com/projects/esp-idf/en/stable/esp32s3/api-reference/peripherals/i2s.html
- Espressif, ESP-IDF GPIO documentation: https://documentation.espressif.com/projects/esp-idf/en/v6.1/esp32s3/api-reference/peripherals/gpio.html
- STMicroelectronics, IIS3DWB product documentation: https://www.st.com/en/mems-and-sensors/iis3dwb.html
- PostgreSQL documentation: https://www.postgresql.org/docs/
- FastAPI documentation: https://fastapi.tiangolo.com/
- Eclipse Mosquitto documentation: https://mosquitto.org/documentation/
- scikit-learn documentation: https://scikit-learn.org/stable/

---

## 20. Final recommendation

The winning version is not the one with the most features. It is the one that produces a **repeatable physical fault, captures valid data, detects it, explains it, and survives a live demonstration**.

Prioritise measurement integrity and repeatability over flashy AI claims. The strongest judging story is a transparent chain from physical fault → sensor waveform → extracted features → model output → actionable explanation.
