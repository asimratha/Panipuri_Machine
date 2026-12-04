VERSION: V2.1.0
NOTES:
I2C binary OTA receiver, smooth WS2812B LED feedback, and SPIFFS persistence for Panipuri Slave TFT ESP32.
- Added non-blocking `0xB5` binary I2C OTA flashing (`SOTA_START` / `Update.write` / `SOTA_END`) with `WiFi.mode(WIFI_OFF)` preserved 24x7.
- Reports firmware version (`pkt[5]=2, pkt[6]=1`) to Master over 2-way I2C telemetry.
- Includes Green flash on dispense completion, pure Yellow low-water alert, and `0->255->0->OFF` gamma White mixing fade.
