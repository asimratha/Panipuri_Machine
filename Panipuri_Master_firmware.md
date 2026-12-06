VERSION: V4.2.0
NOTES:
- Added [P-35] automatic phone-to-Master DS1307 RTC time sync (`setTime:YYYY,MM,DD,HH,MN,SS`) with soft-clock fallback.
- Added wireMutex I2C bus protection and valid-RTC (>= 2024) guard to prevent false daily resets on 0,0.
