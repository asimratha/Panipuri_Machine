VERSION: V2.5.0
NOTES:
Fast Master BLE OTA and pipelined 2 KB Slave I2C relay OTA (V2.4.0 -> V2.5.0).
- Paces Slave OTA over I2C in 2 KB batches and waits for SOTA_END flush before returning OTA_SUCCESS.
- Keeps fast Core 1 otaRxQueue (508B / WRITE_NR / 4 KB ACK) and iot.epanipuricart.co.in HTTP telemetry intact.
