# Hardware Test Plan

## Test stages

### Stage 1 — Component characterization

- Confirm identity and revision of each component.
- Verify sensor configuration readback.
- Measure output rate and timestamp behavior.
- Verify bus error handling and recovery.
- Characterize noise and bias against appropriate references.

### Stage 2 — Integrated bench tests

- Simultaneous sensor acquisition.
- Timestamp ordering and drift.
- Sequence counter and integrity-check behavior.
- Sensor saturation reporting.
- GNSS loss and reacquisition.
- Storage throughput and capacity.
- Power interruption and recovery.
- Thermal behavior within component limits.

### Stage 3 — Data pipeline validation

- Export records and validate against the software telemetry schema.
- Verify unit, frame, and calibration metadata.
- Inject missing, duplicate, stale, and corrupted samples.
- Confirm the software detects rather than conceals faults.
- Compare hardware timing with an independent reference.

### Stage 4 — Non-flight system validation

- Vibration fixture characterization.
- Mounting orientation repeatability.
- Enclosure and connector retention.
- Power and electromagnetic compatibility assessment.

Any future aircraft installation or operational evaluation requires separate authorization and qualified review. This plan does not authorize flight use.
