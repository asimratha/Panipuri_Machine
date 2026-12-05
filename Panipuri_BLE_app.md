VERSION: 1.5.0
NOTES:
Manual scan-select connection, direct raw.githubusercontent.com downloads, and fast Master + Slave BLE OTA.
- Removed startup auto-reconnect and Saved Last Device card (tap machine from scan list to connect).
- Direct CDN downloads (`raw.githubusercontent.com`) with manifest cache-buster for instant non-blocking APK & .bin downloads.
- Fixed MTU chunk clamp (`20..508B`), `2 ms` WRITE_NR pacing, and `2 KB`-batched Slave I2C OTA.
