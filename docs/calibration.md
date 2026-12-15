# Calibration and Installation Metadata

## Required metadata

For each instrumented unit, preserve:
- hardware revision and serial identifier
- sensor manufacturer, part, and serial identifier where available
- firmware and driver versions
- calibration procedure, date, and calibration version
- mounting location and orientation
- declared coordinate frame
- sample rate and sensor range
- timestamp source and synchronization quality

## Calibration scope

The calibration plan should separately address:
- accelerometer bias, scale factor, and axis alignment
- gyroscope bias and temperature behavior
- barometer offset and temperature behavior
- GNSS antenna/receiver configuration
- timebase offset, drift, and synchronization
- complete assembly axis orientation relative to its mounting reference

## Validation

Use appropriate reference equipment and documented procedures. Retain raw calibration observations, fitted coefficients, residuals, uncertainty estimates, and acceptance criteria.

Calibration does not make a panel-mounted IMU a center-of-gravity sensor or a certified structural-load measurement device.
