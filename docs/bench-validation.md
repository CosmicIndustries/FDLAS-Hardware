# FDLAS Bench Validation Protocol — Prototype 0

**Related software:** [FDLAS repository](https://github.com/CosmicIndustries/Open-FOQA) · [SGDE platform vision](https://github.com/CosmicIndustries/Open-FOQA/blob/main/docs/platform-vision.md) · [Telemetry contract](https://github.com/CosmicIndustries/Open-FOQA/blob/main/docs/telemetry-contract.md)

This protocol validates the optional physical recorder after the FlightGear-first software vertical slice. Simulator-based tests and physical bench tests must be reported separately.


**Status:** Test protocol draft; no physical test results are claimed.

## Purpose

Establish whether the proposed Teensy 4.1-based acquisition platform can preserve synchronized, loss-detectable measurements from an external IMU, GNSS receiver, and barometer while recording locally.

This protocol deliberately separates:
- design review and software tests that can be run now;
- hardware bench tests that require the assembled prototype;
- aircraft installation or flight evaluation, which is outside this protocol.

## Test configuration record

For every run, record:
- board model/revision and processor/firmware build ID;
- sensor manufacturer, exact part number, module revision, and configuration;
- sensor ranges, ODR, filters, FIFO settings, and interface clock rates;
- firmware commit, compiler/toolchain versions, and build flags;
- storage card manufacturer/model/capacity and filesystem;
- power-supply voltage/current limit and measured rail behavior;
- fixture, reference instrument, mounting orientation, temperature, and test date;
- expected sample rates and all enabled channels.

## Acceptance tests

| ID | Test | Method | Pass condition |
|---|---|---|---|
| HW-001 | Sensor identity/configuration | Read device IDs and configuration registers at startup | Exact expected IDs/configuration recorded; mismatch is a hard fault |
| HW-002 | Sustained acquisition | Run all channels concurrently for at least 60 minutes | Measured rates meet the declared configuration; no unexplained sequence gaps |
| HW-003 | Timing monotonicity | Capture per-sample or per-block timestamps | No backwards timestamps; clock discontinuities are explicitly flagged |
| HW-004 | Timing jitter | Compare sample intervals to configured ODR | Distribution and outliers recorded; limits set from sensor/analysis requirements, not guessed |
| HW-005 | Inter-sensor alignment | Compare IMU, GNSS time pulse/time metadata, and barometer timing | Offset and uncertainty measured and included in session metadata |
| HW-006 | Data integrity | Inject or simulate dropped/corrupted frames | Sequence gaps and checksum failures are detected; corrupted records are not silently accepted |
| HW-007 | Saturation | Apply controlled sensor stimulus within rated limits and test configured range flags | Saturation/range status is represented in recorded data |
| HW-008 | Storage throughput | Record maximum configured channel set with integrity metadata | No write-induced acquisition loss at the tested configuration |
| HW-009 | Power interruption | Interrupt bench power at controlled points | Recovery behavior documented; incomplete final record detectable; prior committed data remains readable |
| HW-010 | GNSS outage/reacquisition | Remove antenna view or use a controlled GNSS simulator/test setup | Fix loss/reacquisition and UTC-correlation validity are explicit; monotonic clock continues |
| HW-011 | Schema export | Export representative records and validate against the software JSON Schema | All valid records pass; malformed records fail with actionable errors |
| HW-012 | Calibration traceability | Apply documented static orientation/reference checks | Calibration ID, coefficients, units, and procedure are retained with the session |

## Required measurements

Do not report only an average. Capture:
- samples expected, received, and persisted per channel;
- sequence gaps, duplicate samples, malformed frames, and CRC failures;
- sample-interval minimum, median, 95th, 99th percentile, and maximum;
- timestamp offset, drift, and uncertainty between sources;
- storage write latency distribution and longest blocking interval;
- power rail minimum/maximum and reset/brownout count;
- sensor temperature and relevant environmental conditions.

## Bench fixture sequence

1. Verify power rails and current draw without sensors.
2. Attach one sensor at a time; confirm identity and configuration.
3. Verify each sensor's native output rate and timestamp behavior.
4. Enable simultaneous acquisition and local recording.
5. Run a sustained capture at the selected configuration.
6. Introduce controlled faults: disconnect/reconnect sensor, corrupt a frame, create a sequence gap, remove GNSS, and interrupt power.
7. Export the recording and validate it with the FDLAS software test suite.
8. Repeat after firmware changes and compare results.

## What can be tested before hardware exists

- JSON Schema structure and representative valid/invalid records.
- Parser behavior for missing, duplicate, stale, and malformed records once implemented.
- Sequence-counter and CRC logic using deterministic software fixtures.
- File recovery logic using simulated truncated recordings.
- Synthetic timing-jitter and sample-loss cases.

These are software/design tests only. They do not establish sensor accuracy, physical timing, vibration performance, power integrity, or hardware reliability.

## Release gate

A prototype report may claim only the exact tests run, configuration used, measured results, and known limitations. No pass may be inferred from a datasheet or from successful compilation. No flight use is authorized by completion of this protocol.
