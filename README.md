# FDLAS Hardware

**Optional physical acquisition hardware for the Flight Dynamics & Landing Analysis System (FDLAS).**

FDLAS is the first aviation-domain module in the broader SimGear Development Environment (SGDE) direction. Initial development starts in FlightGear; this hardware project is not required for the first software milestones.

- **FDLAS software:** https://github.com/CosmicIndustries/Open-FOQA
- **SGDE platform vision:** https://github.com/CosmicIndustries/Open-FOQA/blob/main/docs/platform-vision.md
- **FDLAS software architecture:** https://github.com/CosmicIndustries/Open-FOQA/blob/main/docs/architecture.md
- **FDLAS telemetry contract:** https://github.com/CosmicIndustries/Open-FOQA/blob/main/docs/telemetry-contract.md

> **Status:** architecture and engineering scaffold. Teensy 4.1 is the provisional bench-prototype controller. No sensor has been finalized, no physical prototype has been tested, and no flight-test validation, aircraft approval, or certified function is claimed.

## Development sequence

1. Develop the first acquisition and analysis workflow using FlightGear simulation data.
2. Validate FDLAS telemetry semantics and event analysis using repeatable simulator scenarios.
3. Build this physical recorder as an optional bench project to compare simulated data with independent measurements.
4. Consider hardware-in-the-loop only after the interfaces and safety boundaries are explicit.

No hardware purchase is required to begin FDLAS or SGDE development.

## Current prototype direction

The first balanced bench prototype may use a Teensy 4.1 development board, an independently selected external 6-axis IMU, a UART GNSS receiver, a barometric pressure sensor, and local microSD recording. Removable storage is the initial data-export path; wireless is deferred.

This is a later optional integration path. The controller choice is provisional and must be confirmed by sustained end-to-end bench measurements. Sensor part numbers and acquisition rates remain open pending datasheet comparison and bench characterization.

## Design boundary

The hardware system acquires, timestamps, calibrates, validates, buffers, stores, and/or transmits physical measurements. The FDLAS software owns canonical ingestion, flight-event detection, analysis, replay, visualization, and reporting.

## Measurement conventions

The planned body frame is FRD: X forward, Y right, Z down. Raw accelerometer samples are specific force, not automatically gravity-compensated acceleration. Gyroscopes report angular rate, not attitude. Sensor orientation, mounting location, calibration, and sample-clock metadata are essential.

The software interface is the [FDLAS telemetry contract](https://github.com/CosmicIndustries/Open-FOQA/blob/main/docs/telemetry-contract.md).

## Documentation map
- [Hardware architecture](docs/architecture.md)
- [Hardware requirements](docs/requirements.md)
- [Sensor evaluation](docs/sensor-evaluation.md)
- [Calibration](docs/calibration.md)
- [Data interface](docs/data-interface.md)
- [Test plan](docs/test-plan.md)
- [Prototype selection](docs/prototype-selection.md)
- [Bench validation protocol](docs/bench-validation.md)

## Safety boundary

This is experimental instrumentation, not a certified flight data recorder, structural-load monitor, or approved aircraft system. Initial development is restricted to bench fixtures and simulator-generated reference data. Any actual-aircraft installation, wiring, mounting, or electrical connection requires appropriate owner/operator authorization and qualified maintenance review.

## Origin

The software repository originated as a fork of JA3297/Open-FOQA. The upstream tree contained no reusable firmware, sensor drivers, PCB design, enclosure CAD, BOM, sample data, or analysis code. Its contribution is the initial concept, not a functioning implementation.