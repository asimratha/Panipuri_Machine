VERSION: V4.1.0
NOTES:
- Removed redundant otaMode enum, write-only slaveOtaStatus, and duplicate setup() parse call.
- Preserves unified 14B 0xA5 + legacy FW 3.6.0 telemetry, direct BLE OTA, & legacy compatibility.
