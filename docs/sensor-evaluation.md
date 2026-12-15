# Sensor Evaluation

## Candidate categories

The following are candidate classes only; no part has been selected or validated.

### 6-axis IMU

Evaluate accelerometer and gyroscope as one synchronized measurement subsystem. Candidate families may include Bosch BMI088 and TDK InvenSense ICM-42688-P, but selection requires direct datasheet comparison and bench testing.

Compare:
- acceleration and angular-rate ranges
- noise density and resolution
- bandwidth and configurable low-pass filters
- output data rate and FIFO behavior
- temperature range and bias stability
- vibration rectification / cross-axis sensitivity
- timestamp support and synchronization
- driver and tooling maturity
- availability and lifecycle

### GNSS

Evaluate receiver update rate, timestamping, velocity quality, antenna requirements, fix validity, and behavior during signal loss. Retain quality indicators; do not treat position-derived velocity as interchangeable with inertial acceleration.

### Barometer

Evaluate pressure resolution, noise, drift, temperature compensation, response time, altitude conversion assumptions, and venting requirements.

## Evaluation discipline

Record datasheet revision and test conditions. Test candidate modules on a stable bench fixture before committing a PCB footprint. Do not treat breakout-board performance as equivalent to a final installed design.
