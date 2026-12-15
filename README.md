# FDLAS Hardware

**Hardware and embedded acquisition platform for the Flight Dynamics & Landing Analysis System (FDLAS).**

This repository contains the physical recorder and sensor-side implementation. It is intentionally separate from the FDLAS software repository:

- **Software:** https://github.com/CosmicIndustries/Open-FOQA
- **Hardware:** https://github.com/CosmicIndustries/FDLAS-Hardware

> **Status:** architecture and engineering scaffold only. No selected hardware design, tested prototype, flight-test validation, aircraft approval, or certified function is claimed.

## Design boundary

The hardware system acquires, timestamps, calibrates, validates, buffers, stores, and/or transmits measurements. The software repository owns canonical telemetry ingestion, event detection, flight analysis, replay, visualization, and reporting.

Hardware should not make pilot-performance judgments or label events as "hard landings". It should faithfully preserve measurements and metadata.

## Initial system concept

Potential instrumentation elements, subject to requirements and bench evaluation:

- 6-axis MEMS IMU (3-axis accelerometer + 3-axis gyroscope)
- GNSS receiver
- Barometric pressure sensor
- Microcontroller / acquisition processor
- Local nonvolatile storage
- Real-time clock or disciplined timestamp source
- Independent power supply and protection
- USB or other documented data interface

These are candidates, not finalized component selections. Sensor ranges, noise, bandwidth, temperature behavior, timestamp performance, storage integrity, and mounting sensitivity must be assessed before part selection.

## Repository map

```text
.
├── docs/
│   ├── architecture.md
│   ├── requirements.md
│   ├── sensor-evaluation.md
│   ├── calibration.md
│   ├── data-interface.md
│   └── test-plan.md
├── firmware/
│   └── README.md
├── electronics/
│   └── README.md
├── mechanical/
│   └── README.md
├── bom/
│   └── README.md
├── test/
│   ├── bench/
│   └── fixtures/
└── README.md
```

## Measurement and coordinate conventions

The planned body frame is FRD:
- X positive forward
- Y positive right
- Z positive down

Raw accelerometer samples are specific force, not automatically gravity-compensated acceleration. Gyroscopes report angular rate, not attitude. Sensor orientation, mounting location, calibration, and sample-clock metadata are essential.

The software interface is defined in the FDLAS software repository's versioned telemetry contract. Hardware-side encoders must conform to that contract or provide a documented adapter mapping.

## Safety and installation boundary

This is an experimental instrumentation project, not a certified flight data recorder, structural-load monitor, or approved aircraft system. A bench prototype must not be connected to or installed in an aircraft in a way that affects aircraft systems or airworthiness. Any actual-aircraft installation, wiring, mounting, or electrical connection requires appropriate review and authorization by the aircraft owner/operator and qualified maintenance personnel.

Initial development should use bench fixtures and FlightGear-generated reference data.


## Relationship to upstream

The software repository originated as a fork of JA3297/Open-FOQA. The upstream tree contains only a README, license, and repository metadata files; it provides no reusable firmware, sensor drivers, PCB design, enclosure CAD, BOM, sample data, or analysis code. Its useful contribution is the initial concept: a low-cost GA flight-data recorder paired with a separate analysis pipeline. Those proposed features are treated as design intentions, not verified capabilities.

Upstream audit: https://github.com/JA3297/Open-FOQA
Software: https://github.com/CosmicIndustries/Open-FOQA
