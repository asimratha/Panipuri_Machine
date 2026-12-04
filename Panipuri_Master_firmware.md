VERSION: V2.1.0
NOTES:
App-driven BLE binary OTA and Single-Wi-Fi Gateway stability update for Panipuri Master ESP32.
- Added direct BLE binary OTA (`OTA_MASTER_START` / `OTA_END`) via ESP32 `Update.h` (no direct Wi-Fi download required).
- Added length-aware binary I2C relay (`OTA_SLAVE_START` / `0xB5` frame) to update all connected Slaves wirelessly over BLE -> Master -> I2C.
- Exposed Master & Slave firmware versions (`mVer`, `sVer`) in `getStatus` and `fwVersion`.
