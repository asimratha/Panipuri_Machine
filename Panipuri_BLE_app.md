VERSION: 1.7.0
NOTES:
Cache-busted GitHub APK/.bin downloads and fast Master (12 KB) + Slave (6 KB) BLE OTA streaming.
- Fixed GitHub CDN stale binary cache by adding `?t=` cache-buster to `.apk` and `.bin` download URLs.
- Boosted Master BLE OTA window to 12 KB and Slave BLE OTA window to 6 KB (3 ms WRITE_NR pacing).
