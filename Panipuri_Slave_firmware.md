VERSION: V2.2.0
NOTES:
Slave TFT ESP32 I2C binary OTA test release (2.1.0 -> V2.2.0).
- Increments `FW_MAJOR=2`, `FW_MINOR=2` (`sVer: 2.2.0` over 2-way I2C telemetry).
- Verifies Master-to-Slave `0xB5` binary I2C OTA (`SOTA_START` / `Update.write` / `SOTA_END`) with `WiFi.mode(WIFI_OFF)` permanent 24x7.
