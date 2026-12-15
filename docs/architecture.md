# Hardware Architecture

## 1. Responsibility

The hardware platform is responsible for measurement acquisition and trustworthy recording. It must not own flight-event interpretation.

Responsibilities:
- Acquire sensor measurements at documented native rates.
- Timestamp each sample or sample block.
- Preserve raw values and sensor status.
- Apply only documented sensor-level calibration.
- Detect and report saturation, bus errors, dropped samples, clock faults, and storage failures.
- Buffer and persist data without silent loss.
- Export records compatible with the FDLAS software telemetry contract.

## 2. Functional blocks

```text
   IMU ───────────────┐
   GNSS ──────────────┤
   Barometer ─────────┤
   Optional sensors ──┘
            │
            ▼
    Acquisition MCU
    ├── sensor drivers
    ├── timestamping
    ├── calibration metadata
    ├── health monitoring
    └── packet framing
       │           │
       ▼           ▼
  Local storage  Data interface
       │           │
       └─────┬─────┘
             ▼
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

A sensor mounted to a panel or cabin structure measures motion at that installation point. Rotational motion and local vibration can make those readings differ from center-of-gravity motion. Installation location and orientation must therefore be recorded. The system must not present panel measurements as certified aircraft structural loads.

## 5. Timebase

The acquisition subsystem must specify:
- timestamp source
- timestamp resolution
- expected accuracy / uncertainty
- synchronization behavior
- monotonicity behavior during GNSS loss or restart
- sample ordering and dropped-sample detection

Do not infer precision from timestamp field width alone.

## 6. Interface to software

The FDLAS software repository defines the canonical telemetry schema. Hardware may use a compact binary format internally, but the exported representation must map unambiguously to the canonical schema, including:
- units
- frame (FRD)
- sensor identity and calibration
- sample timing
- validity and saturation flags
- raw versus derived measurements

Protocol details are specified in [data-interface.md](data-interface.md).

## 7. Software / hardware separation

The hardware repository owns sensor drivers, embedded acquisition, clocking, buffering, storage, and power. The software repository owns acquisition adapters, flight-event interpretation, analysis, replay, and reporting.
