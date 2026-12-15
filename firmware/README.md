# Firmware

Embedded acquisition firmware lives here.

Expected responsibilities:
- sensor initialization and configuration
- sample acquisition and timestamping
- calibration application and version tracking
- FIFO and buffer management
- sequence numbering and data integrity
- storage and/or transport
- device health and fault reporting

Keep event detection, landing classification, and pilot analytics in the FDLAS software repository. No MCU, RTOS, language, or hardware target is selected yet.
