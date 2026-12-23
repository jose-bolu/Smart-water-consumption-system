# Smart Water Consumption System

**IoT-Based Smart Water Tank Monitoring and Household Water Consumption System**

This project proposes an ESP32-based system for monitoring overhead water-tank levels, measuring household water consumption, automating pump operation, and reporting system status through the Blynk IoT platform.

## Project objectives

- Measure tank water level and estimate available volume using a waterproof JSN-SR04T ultrasonic sensor.
- Measure instantaneous flow and cumulative household water consumption using a YF-S201 Hall-effect flow sensor.
- Automate pump operation using configurable low- and high-level thresholds with hysteresis.
- Detect dry-run conditions and sensor faults, then stop the pump and activate local alerts.
- Provide live telemetry, alerts, and remote controls through a Blynk IoT dashboard.
- Keep core pump safety and control logic running locally on the ESP32, including during internet outages.

## Main technologies and components

- ESP32 development board
- JSN-SR04T waterproof ultrasonic sensor
- YF-S201 water-flow sensor
- Pump relay and water pump
- Status LEDs and audible buzzer
- Blynk IoT
- Embedded C++ (Arduino framework or ESP-IDF)

## Repository structure

```text
.
├── README.md
└── docs/
    └── Smart-Water-Consumption-System-Proposal.docx
```

The project proposal is intended to be stored in `docs/`. Firmware, hardware diagrams, calibration data, and demonstration materials can be added as implementation progresses.

## Project status

**Current stage:** Project proposal and system planning.

The proposed deliverables include a working hardware prototype, Blynk mobile dashboard, documented ESP32 firmware, circuit schematics, calibration results, and a demonstration.

## Safety note

The prototype involves water and electrically powered pump equipment. Use appropriately rated isolation, enclosures, power supplies, and protective devices; have mains-voltage wiring handled by a qualified person.

## Academic project

Group G — Smart Water Consumption System.
