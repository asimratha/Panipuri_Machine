VERSION: V2.7.0
NOTES:
High-speed BLE/I2C OTA pipeline (`32`-slot BLE RX queue, `400 kHz` I2C, `40`-slot I2C queue, Slave flash verification).
- Master OTA uses 12 KB ACK window over 32-slot otaRxQueue; Slave I2C relay runs at 400 kHz with 240B frames and 3x NACK retry.
- Verifies Slave `txOtaStatus == 2` over I2C after `SOTA_END` before notifying `OTA_SUCCESS`.
