VERSION: V2.7.0
NOTES:
400 kHz I2C OTA, localized non-blocking TFT progress, and strict CRC/Seq/Size flash verification (`FW_MAJOR=2, FW_MINOR=7`).
- Eliminated `tft.fillScreen` SPI stalls during 5% progress redraws (`fillRect` only) and expanded `i2cRxQueue` to 24 slots x 260B.
- Aborts on CRC/Seq/Write errors (`txOtaStatus=3`) and checks `slaveOtaWritten == slaveOtaSize` before `Update.end(true)`.
