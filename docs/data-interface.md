# Hardware Data Interface

## Objective

Provide a versioned, loss-detecting boundary between the recorder and FDLAS software.

## Requirements

Every exported record or sample block must identify:
- protocol version
- hardware unit / source ID
- timestamp and timebase
- sequence number
- sensor channel and units
- coordinate frame where applicable
- validity and saturation status
- calibration version
- firmware version

Use a checksum/CRC or equivalent integrity mechanism for framed binary transport. Detect sequence gaps and report them explicitly.

## Initial export target

The software repository defines the canonical telemetry record at:

`https://github.com/CosmicIndustries/Open-FOQA/blob/main/schemas/telemetry-v0.1.schema.json`

An internal binary representation is acceptable for performance, provided the export mapping is complete and documented. Do not invent or silently convert missing values to zero.

## Transport decision

Transport is intentionally undecided. Candidate options include removable storage, USB serial, or a documented local network stream. Select only after throughput, reliability, usability, and threat-model evaluation.
