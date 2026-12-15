# Hardware Requirements — Initial Draft

**System context:** FDLAS begins with FlightGear simulation telemetry. These requirements apply to a later optional physical acquisition path. See the [SGDE platform vision](https://github.com/CosmicIndustries/Open-FOQA/blob/main/docs/platform-vision.md), [FDLAS software architecture](https://github.com/CosmicIndustries/Open-FOQA/blob/main/docs/architecture.md), and [telemetry contract](https://github.com/CosmicIndustries/Open-FOQA/blob/main/docs/telemetry-contract.md).


This is a requirements baseline, not a claim that any candidate device meets these targets. Values below are open engineering questions until validated against the analysis use cases and candidate sensor datasheets.

## Measurement requirements

| Area | Requirement |
|---|---|
| Linear sensing | 3-axis accelerometer; raw specific force retained |
| Angular sensing | 3-axis gyroscope; angular rate retained |
| Position / velocity | GNSS position, groundspeed, fix quality and timing |
| Pressure | Barometric pressure with sensor temperature where available |
| Time | Common monotonic acquisition clock; UTC correlation when available |
| Storage | Recoverable recording after interrupted power |
| Data integrity | Sequence counters, CRC or equivalent integrity checks, explicit drop/error flags |
| Calibration | Versioned calibration constants and traceable calibration procedure |
| Export | Documented format that maps to FDLAS canonical telemetry |

## Performance questions to resolve

1. Required accelerometer range and resolution for all intended phases, including runway vibration and transient loads.
2. Required gyro range and noise density.
3. Sensor bandwidth and anti-alias filtering for vibration analysis.
4. Native sample rates and sustainable simultaneous acquisition rates.
5. GNSS update rate and timestamp alignment.
6. Barometer response and environmental sensitivity.
7. Clock stability, synchronization, and drift.
8. Storage throughput, capacity, endurance, and fault recovery.
9. Power runtime and brownout behavior.
10. Thermal range and vibration tolerance.

## Initial engineering rule

Do not lock a sampling rate or sensor model based on a marketing headline. Compare datasheet bandwidth, noise, range, ODR, internal filtering, FIFO behavior, bus bandwidth, and timestamp characteristics. Confirm end-to-end performance with a calibrated bench test.

## Non-functional requirements

- No silent data loss.
- Reproducible firmware builds.
- Explicit firmware and hardware revision identifiers.
- Safe power-up and shutdown behavior.
- No aircraft control outputs.
- No installation assumption that bypasses aircraft maintenance or airworthiness review.
