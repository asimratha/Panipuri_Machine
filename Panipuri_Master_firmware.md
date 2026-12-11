VERSION: V6.3.0
NOTES:
- Master update: eliminates false Clock Battery Dead (0,0) alerts when a Slave is unplugged (`Wire.setTimeOut(15)`, 150ms RTC lock + dual read) and streams BLE-gated Cleaning Mode drain state (`CD:` / `cd` JSON).
