# FDLAS Hardware

**Hardware and embedded acquisition platform for the Flight Dynamics & Landing Analysis System (FDLAS).**

This repository contains the physical recorder and sensor-side implementation. It is intentionally separate from the FDLAS software repository:

- **Software:** https://github.com/CosmicIndustries/Open-FOQA
- **Hardware:** https://github.com/CosmicIndustries/FDLAS-Hardware

> **Status:** architecture and engineering scaffold. The Teensy 4.1 is the provisional bench-prototype controller selection. No sensor has been finalized, no physical prototype has been tested, and no flight-test validation, aircraft approval, or certified function is claimed.

## Current prototype direction

The first balanced bench prototype will use a Teensy 4.1 development board, an independently selected external 6-axis IMU, a UART GNSS receiver, a barometric pressure sensor, and local microSD recording. Removable storage is the initial data-export path; wireless is deferred.

The controller choice is provisional and must be confirmed by sustained end-to-end bench measurements. Sensor part numbers and acquisition rates remain open pending datasheet comparison and bench characterization.

See:
- [Prototype selection decision](docs/prototype-selection.md)
- [Bench validation protocol](docs/bench-validation.md)
- [Hardware requirements](docs/requirements.md)
- [Sensor evaluation](docs/sensor-evaluation.md)

## Design boundary

The hardware system acquires, timestamps, calibrates, validates, buffers, stores, and/or transmits measurements. The software repository owns canonical telemetry ingestion, event detection, flight analysis, replay, visualization, and reporting.

Hardware should not make pilot-performance judgments or label events as "hard landings". It should faithfully preserve measurements and metadata.

## Measurement conventions

The planned body frame is FRD: X forward, Y right, Z down. Raw accelerometer samples are specific force, not automatically gravity-compensated acceleration. Gyroscopes report angular rate, not attitude. Sensor orientation, mounting location, calibration, and sample-clock metadata are essential.

The software interface is the versioned telemetry contract in the software repository. Hardware-side encoders must conform to that contract or provide a documented adapter mapping.

## Safety boundary

This is experimental instrumentation, not a certified flight data recorder, structural-load monitor, or approved aircraft system. Initial development is restricted to bench fixtures and simulator-generated reference data. Any actual-aircraft installation, wiring, mounting, or electrical connection requires appropriate owner/operator authorization and qualified maintenance review.

## Origin

The software repository originated as a fork of JA3297/Open-FOQA. The upstream tree contained no reusable firmware, sensor drivers, PCB design, enclosure CAD, BOM, sample data, or analysis code. Its contribution is the initial concept, not a functioning implementation.
