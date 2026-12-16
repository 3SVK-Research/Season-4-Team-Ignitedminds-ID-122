# Season-4-Team-Ignitedminds-ID-122

Official isolated research repository for **Team Ignitedminds (ID: 122)** — National Research & Cloud Innovation Challenge Season 4 by 3SVK.

## Team details

- **Team Name / ID:** Ignitedminds (ID: 122)
- **Team Leader:** Kalaiyarasu R — SNS College of Engineering (Autonomous)
- **GitHub Profile:** https://github.com/KALAIYARASU364

## Project: EdgeGuard — Smart Industrial Predictive Maintenance & Safety Monitoring

EdgeGuard is a research prototype for monitoring industrial machines using low-cost IoT sensors, edge-side condition checks, and a cloud-ready telemetry service. It demonstrates how temperature, vibration, and motor-current readings can be collected, validated, analysed, and presented as machine-health alerts.

**Prototype status:** This repository includes a software simulator, Flask telemetry API/dashboard, baseline threshold-based health checks, ESP32 firmware starter template, tests, and a research-paper draft. The firmware needs appropriate sensors, wiring checks, and calibration before hardware use. This prototype is not certified safety equipment and does not claim validated remaining-useful-life prediction.

## 1. Problem statement

Unexpected machine stoppages can cause production delays, maintenance costs, and safety risks. Periodic manual inspections may miss developing faults between inspection intervals. EdgeGuard explores continuous condition monitoring using sensor telemetry and explainable threshold-based alerts.

## 2. Objectives

- Collect temperature, vibration, and current measurements.
- Validate incoming sensor values and reject malformed/out-of-range data.
- Calculate a transparent machine-health status.
- Expose telemetry through a REST API.
- Display recent readings and alerts in a lightweight dashboard.
- Provide an ESP32 firmware starting point for later hardware integration.

## 3. Official 3SVK repository submission requirements

All project components are committed inside this repository:

- `paper.md` — Technical Write-up / Research Paper submission
- `src/` — Source Code, Jupyter Notebooks, and Implementation Scripts
- `assets/` — Diagrams, Documentation, and Media Assets

These official required areas are included in this project package.

## 4. System architecture

```mermaid
flowchart LR
    A[Temperature Sensor] --> D[ESP32 Edge Node]
    B[Vibration Sensor] --> D
    C[Current Sensor] --> D
    D --> E[Wi-Fi / HTTP]
    E --> F[Flask Telemetry API]
    F --> G[Validation + Health Rules]
    G --> H[(In-memory Prototype Store)]
    H --> I[Web Dashboard]
    G --> J[Alert Status]
```

Editable diagram source: `assets/diagrams/architecture.mmd`.

## 5. Repository structure

```text
Season-4-Team-Ignitedminds-ID-122/
├── README.md
├── LICENSE
├── paper.md
├── requirements.txt
├── .gitignore
├── src/
│   ├── app.py
│   ├── simulator.py
│   ├── edgeguard/
│   │   ├── __init__.py
│   │   └── health.py
│   └── firmware/
│       └── edgeguard_esp32.ino
├── tests/
│   └── test_health.py
├── data/
│   └── sample_telemetry.csv
├── assets/
│   └── diagrams/
│       └── architecture.mmd
└── docs/
    ├── methodology.md
    ├── hardware.md
    ├── api.md
    └── evaluation_plan.md
```

## 6. Quick start (Windows)

Create and activate a virtual environment:

```powershell
py -m venv .venv
.\\.venv\\Scripts\\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
```

Start the API and dashboard:

```powershell
python src/app.py
```

Open `http://127.0.0.1:5000` in your browser.

In a second terminal, activate the same virtual environment and run the simulator:

```powershell
python src/simulator.py
```

Run the tests:

```powershell
python -m unittest discover -s tests -v
```

## 7. API endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/` | Dashboard |
| GET | `/health` | Service health |
| GET | `/api/telemetry` | Recent telemetry |
| POST | `/api/telemetry` | Submit one sensor record |

Example JSON request:

```json
{
  "device_id": "ESP32-EDGE-01",
  "temperature_c": 42.5,
  "vibration_g": 0.18,
  "current_a": 1.7
}
```

## 8. Health rules and hardware integration

The initial configurable rules are documented in `docs/methodology.md`. They are demonstration thresholds, not universal industrial limits. Calibrate them for the actual motor, sensor mounting, operating speed, load, and manufacturer specifications before field use.

The firmware template is `src/firmware/edgeguard_esp32.ino`. It currently provides a starting point for:
- DS18B20 temperature sensor (OneWire)
- Analog vibration sensor module
- Analog current-sensor module

Pin assignments and conversion factors are placeholders. Confirm the exact sensor models, ESP32 ADC characteristics, voltage ranges, wiring, and calibration before powering hardware. Never connect industrial mains voltage directly to an ESP32.

## 9. Research and evaluation

Read `paper.md`, `docs/methodology.md`, and `docs/evaluation_plan.md`. Included sample data is synthetic and intended only for software testing. Replace it with properly collected, labelled experimental data before reporting measured accuracy or research conclusions.

## 10. Current limitations and future work

- Prototype storage is in-memory; data is lost when the server stops.
- The baseline uses transparent threshold rules, not a trained predictive model.
- The API has no authentication or TLS and must not be exposed publicly as-is.
- The dashboard is intended for demonstration, not operational control.
- Future work: persistent database, authenticated transport, MQTT, calibrated sensor acquisition, labelled fault datasets, model validation, and controlled field trials.

## 11. Submission checklist

- [ ] Replace draft sections in `paper.md` with your team's verified experimental details.
- [ ] Add team-member details only after confirming them.
- [ ] Test the software on the submission machine.
- [ ] Add genuine hardware photographs and measured readings to `assets/`.
- [ ] Add sensor datasheets and finalised citations to `docs/references.md` when available.
- [ ] Confirm the official 3SVK submission rules, naming, and deadline.
- [ ] Commit all files and verify the GitHub repository contents.

## 12. Team

**Team Ignitedminds (ID: 122)**  
**Team Leader:** Kalaiyarasu R  
**Institution:** SNS College of Engineering (Autonomous)
