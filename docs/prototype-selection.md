# Prototype Selection — Engineering Decision Record 0001

**Related system context:** [SGDE platform vision](https://github.com/CosmicIndustries/Open-FOQA/blob/main/docs/platform-vision.md) · [FDLAS software architecture](https://github.com/CosmicIndustries/Open-FOQA/blob/main/docs/architecture.md) · [FDLAS telemetry contract](https://github.com/CosmicIndustries/Open-FOQA/blob/main/docs/telemetry-contract.md)

**Hardware/software boundary:** this is an optional physical acquisition path. Initial development and validation use FlightGear simulation data; no hardware is needed for the first FDLAS milestones.


**Status:** Provisional selection for bench prototype  
**Decision:** Use a Teensy 4.1 as the first acquisition-controller platform. Do not design the custom PCB yet.

## Why this is the current choice

The initial FDLAS use case is a balanced, multi-sensor recorder: synchronized IMU acquisition, GNSS and barometric context, local recording, data-integrity monitoring, and later export into the canonical FDLAS telemetry contract.

The Teensy 4.1 is selected as a development platform because it offers substantial processing headroom, multiple hardware interfaces, and an onboard microSD socket. This reduces prototype wiring and storage integration work while leaving the sensor subsystem independently replaceable.

This is a **prototype platform decision**, not a claim that the board or any attached sensor has passed qualification. It is not a final production architecture.

## Proposed prototype topology

```text
        External 6-axis IMU
        (SPI preferred)
                 |
                 v
GNSS UART --> Teensy 4.1 <-- I2C/SPI barometer
                 |
          monotonic timer
          sequence counter
          health monitor
                 |
          microSD recording
                 |
        USB export to FDLAS
```

- **Controller:** Teensy 4.1 development board.
- **IMU:** external SPI device; evaluate BMI088 and ICM-42688-P against the requirements before selection.
- **GNSS:** UART receiver with documented update rate, time-pulse capability if available, and fix-quality fields.
- **Barometer:** external sensor, selected after response/noise/temperature comparison.
- **Storage:** onboard microSD socket, using append-safe records and explicit recovery behavior.
- **Power:** independent, protected bench supply for the first prototype. Do not connect to aircraft power.
- **Transport:** removable microSD first; USB is a development/export interface. Wireless is deferred.

## Why not select the other candidates now?

| Candidate | Assessment for this prototype |
|---|---|
| Arduino Nano ESP32 | Capable and inexpensive, but external storage and peripheral integration add work; Wi-Fi is not an initial requirement. Keep as a cost/size alternative. |
| STM32 Nucleo | Strong long-term embedded option, but adds firmware/toolchain complexity before the sensor and timing requirements are proven. Revisit for a custom production design. |
| OpenLog Artemis | Useful reference logger, but its integrated sensor and published sampling claims need direct configuration and throughput verification. It offers less control over the independent sensor architecture we want to evaluate. |

## Explicitly deferred decisions

- Final IMU and sensor part numbers.
- Required IMU range, bandwidth, ODR, and target acquisition rate.
- GNSS model and timing architecture.
- Barometer model.
- Custom PCB and connector pinout.
- Battery chemistry/capacity and enclosure.
- Wireless transport.
- Any aircraft installation.

Do not set a 500 Hz or 1 kHz system requirement merely because a board or sensor advertises that rate. The sustainable end-to-end rate must be measured with all channels enabled, timestamps and integrity checks active, and storage writes occurring.

## Exit criteria before custom PCB

1. Demonstrate continuous simultaneous acquisition on the bench.
2. Measure actual sample rate, jitter, timestamp monotonicity, and inter-sensor alignment.
3. Demonstrate explicit detection of sequence gaps, CRC failures, sensor saturation, and storage errors.
4. Measure sustained write throughput and recovery after abrupt power interruption.
5. Validate exported records against the software repository's telemetry schema.
6. Select sensors from datasheet comparison plus measured bench performance.
7. Record firmware, board, sensor, configuration, calibration, and test-fixture revisions.

## Safety boundary

This prototype is for bench and simulator development. It is not a certified recorder or structural-load instrument. Do not install, wire into, or connect it to aircraft systems without the required owner/operator authorization and qualified maintenance review.
