# EdgeGuard: An IoT-Based Edge and Cloud-Ready Framework for Industrial Machine Condition Monitoring

**Team:** Ignitedminds (ID: 122)  
**Team Leader:** Kalaiyarasu R  
**Institution:** SNS College of Engineering (Autonomous)  
**Challenge:** 3SVK National Research & Cloud Innovation Challenge — Season 4

## Abstract

Industrial machines can experience abnormal operating conditions that develop between scheduled inspections. This paper draft presents EdgeGuard, a prototype architecture for collecting temperature, vibration, and electrical-current telemetry from a machine, validating sensor records, and generating explainable condition alerts. An ESP32 is proposed as the edge node, while a lightweight Python Flask service provides a cloud-ready REST interface and demonstration dashboard. The current implementation includes a software telemetry simulator and configurable threshold rules. It is designed as a reproducible proof of concept rather than a certified industrial safety system. Experimental performance, fault-detection accuracy, and deployment benefits must be established through controlled tests using calibrated sensors and labelled machine-condition data.

**Keywords:** Industrial IoT, predictive maintenance, ESP32, edge computing, condition monitoring, vibration, telemetry, anomaly detection.

## 1. Introduction

Industrial equipment is commonly maintained through scheduled servicing or after a fault occurs. Scheduled maintenance can replace parts before their useful life is exhausted, while reactive maintenance can lead to unplanned downtime. Continuous condition monitoring offers an additional source of information by observing measurable operating parameters.

Temperature, vibration, and current are useful complementary signals. Temperature can indicate overheating or increased friction; vibration can indicate imbalance, looseness, or bearing-related changes; and current can reflect changes in electrical or mechanical load. However, sensor readings must be calibrated and interpreted in relation to the particular machine and operating conditions.

EdgeGuard explores a low-cost architecture that collects these signals, validates the telemetry, and produces transparent alerts for a demonstration dashboard.

## 2. Problem statement

A small-scale monitoring prototype is needed to demonstrate how multiple sensor readings can be collected and interpreted without requiring a complex industrial control system. The prototype should handle invalid data, make its alert logic understandable, and provide a clear path toward cloud integration.

## 3. Objectives

1. Define a multi-sensor telemetry format for an industrial machine.
2. Demonstrate sensor-value validation and basic anomaly rules.
3. Provide a REST API for telemetry ingestion and retrieval.
4. Visualise recent readings and machine status.
5. Prepare an ESP32 firmware template for subsequent hardware testing.
6. Define a repeatable evaluation plan for future experimental validation.

## 4. Proposed system

The proposed system has five layers:

1. **Sensing layer:** temperature, vibration, and current sensors.
2. **Edge layer:** ESP32 reads sensors, performs basic checks, and sends records.
3. **Communication layer:** Wi-Fi and HTTP in the prototype; MQTT may be evaluated later.
4. **Service layer:** Python API validates records and applies configurable health rules.
5. **Presentation layer:** browser dashboard displays telemetry and alert status.

The software prototype separates sensor acquisition from health evaluation. This allows simulated readings to be used before physical hardware is available.

## 5. Methodology

The prototype accepts a record containing device ID, temperature in degrees Celsius, vibration in g, and current in amperes. It rejects missing fields, non-numeric values, non-finite values, and values outside broad configurable input bounds. The health-rule module then evaluates each accepted record.

The demonstration rules use thresholds stored in `src/edgeguard/health.py`. These values are not universal machine limits. A real deployment must determine operating envelopes from manufacturer documentation, sensor datasheets, baseline measurements, and engineering risk assessment.

The software simulator generates synthetic normal and abnormal records so the API and dashboard can be tested reproducibly. Synthetic records are not evidence of real-world fault-detection performance.

## 6. Implementation

The repository includes:
- A Flask REST API and web dashboard.
- A telemetry simulator.
- A reusable validation and health-assessment module.
- Unit tests for normal, warning, and invalid readings.
- An ESP32 Arduino firmware template.
- Sample synthetic telemetry in CSV format.

The API currently uses in-memory storage. This keeps the prototype easy to run locally, but data is not retained after the process exits.

## 7. Evaluation plan

The next research phase should collect labelled data under safe, controlled conditions. Each record should include timestamp, machine identifier, operating speed/load, sensor readings, and an independently verified condition label. Evaluation should report confusion matrix, precision, recall, F1-score, false-alarm rate, missed-detection rate, and end-to-end telemetry latency. Tests should compare the threshold baseline with suitable statistical or machine-learning approaches using a held-out test set.

No accuracy or latency result is claimed in this draft because no validated physical dataset has yet been supplied.

## 8. Limitations

The current system is a proof of concept. It does not estimate remaining useful life, diagnose a specific mechanical fault, or provide a safety interlock. The example firmware uses placeholder ADC conversions and pin assignments that must be adapted to the exact sensor hardware. The prototype API lacks authentication, encryption, persistent storage, and production-grade monitoring.

## 9. Future scope

Future development may include calibrated sensor integration, MQTT transport, a time-series database, authenticated communication, role-based dashboard access, and model training with labelled experimental data. A controlled pilot can evaluate whether the system provides useful early warnings without excessive false alarms.

## 10. Conclusion

EdgeGuard provides a modular starting point for an IoT-based industrial condition-monitoring research prototype. Its contribution at this stage is the integration design, telemetry workflow, explainable baseline rules, and reproducible software demonstration. Physical testing and quantitative validation are required before making claims about predictive-maintenance performance or industrial readiness.

## References

Add verified references before final submission. Suggested source categories:
1. ESP32 technical reference and official documentation from Espressif Systems.
2. Datasheets and application notes for the exact temperature, vibration, and current sensors used.
3. Relevant standards and guidance for machine vibration measurement and condition monitoring, selected with supervisor guidance.
4. Peer-reviewed research on Industrial IoT condition monitoring and predictive maintenance.

Do not cite a source unless it has been consulted and supports the associated statement.
