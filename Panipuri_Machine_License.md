# Panipuri Machine License Registry
#
# Format per machine block (separate machines with `---` or a blank line):
#   Mac Id : XX:XX:XX:XX:XX:XX
#   Customer Name : <Customer / Shop Name>
#   Status : ON | OFF
#   Subscription Date : DD.MM.YYYY
#   Remaining Day : <Plan Validity Days from Subscription Date, e.g. 30>
#
# Renewal Workflow:
#   - App reads Master's Bluetooth MAC (`mMac`) and checks this registry.
#   - Active remaining days are computed dynamically:
#       Expiry Date = Subscription Date + Remaining Day (Plan Days)
#       Live Remaining = Expiry Date - Server Date
#   - When a customer renews payment, update `Subscription Date` to today's
#     date (`DD.MM.YYYY`) and set `Status : ON` & `Remaining Day : 30` (or plan days).
#   - Add your physical Master ESP32 Bluetooth MAC(s) below before flashing V4.3.0+.

Mac Id : B4:BF:E9:FA:81:D6
Customer Name : BBSR-4
Status : OFF
Subscription Date : 07.12.2026
Remaining Day : 5

---
