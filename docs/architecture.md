# Hardware Architecture

## Role in the wider development simulator

This repository contains the optional physical acquisition path for FDLAS. The initial FDLAS development path is FlightGear-first; simulator telemetry is the first source, and this hardware is not required for the first software milestones.

FDLAS is the first aviation-domain module in the broader [SGDE platform direction](https://github.com/CosmicIndustries/Open-FOQA/blob/main/docs/platform-vision.md). The SGDE platform may eventually connect simulation models, engineering experiments, and physical prototypes across multiple invention domains.

## 1. Responsibility

The hardware platform is responsible for physical measurement acquisition and trustworthy recording. It must not own flight-event interpretation.

Responsibilities:
- Acquire sensor measurements at documented native rates.
- Timestamp each sample or sample block.
- Preserve raw values and sensor status.
- Apply only documented sensor-level calibration.
- Detect and report saturation, bus errors, dropped samples, clock faults, and storage failures.
- Buffer and persist data without silent loss.
- Export records compatible with the [FDLAS software telemetry contract](https://github.com/CosmicIndustries/Open-FOQA/blob/main/docs/telemetry-contract.md).

## 2. Functional blocks

```text
   IMU / GNSS / barometer / optional sensors
                    |
                    v
             Acquisition MCU
       drivers • timestamps • calibration
       health monitoring • packet framing
                    |
             +------+-------+
             v              v
        Local storage   Data interface
             +------+-------+
                    v
              FDLAS software
          (separate repository)
```

## 3. Design constraints
- Independent, protected power architecture.
- No aircraft-system write/control path.
- No dependency on an aircraft avionics bus for the first prototype.
- Sensor mounting and orientation must be measurable and documented.
- Data integrity takes priority over display refresh rate.
- Every device output must carry source identity, schema/protocol version, and timing information.
- Preserve raw measurements; derived data must be clearly separated.

## 4. Sensor placement

A sensor mounted to a panel or cabin structure measures motion at that installation point. Rotational motion and local vibration can make those readings differ from center-of-gravity motion. Record installation location and orientation. Do not present panel measurements as certified aircraft structural loads.

## 5. Timebase

Specify timestamp source, resolution, expected accuracy/uncertainty, synchronization behavior, monotonicity during GNSS loss or restart, sample ordering, and dropped-sample detection. Do not infer precision from timestamp field width alone.

## 6. Interface to software

Hardware may use a compact binary format internally, but exported records must map unambiguously to the canonical FDLAS contract, including units, frame (FRD), sensor identity and calibration, sample timing, validity and saturation flags, and raw versus derived measurements.

See the software [architecture](https://github.com/CosmicIndustries/Open-FOQA/blob/main/docs/architecture.md) and [telemetry contract](https://github.com/CosmicIndustries/Open-FOQA/blob/main/docs/telemetry-contract.md).

## 7. Software / hardware separation

This repository owns sensor drivers, embedded acquisition, clocking, buffering, storage, and power. The [FDLAS software repository](https://github.com/CosmicIndustries/Open-FOQA) owns acquisition adapters, flight-event interpretation, analysis, replay, and reporting.