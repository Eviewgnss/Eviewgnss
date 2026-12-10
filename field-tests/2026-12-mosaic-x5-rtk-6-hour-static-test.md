# Field test: mosaic-X5 RTK precision over a 6-hour static session (Eview HB56)

**Test date:** 1 December 2026 · **Data:** Eview + Eview FAE team analysis of the raw SBF log · **Published:** 9 December 2026

Full write-up with plots, method and FAQ: **[mosaic-X5 RTK Accuracy: 6-Hour Static Test Results](https://gnss-solutions.com/mosaic-x5-rtk-accuracy-6-hour-static-test/?utm_source=github&utm_medium=referral&utm_campaign=field_tests)**

## Summary

| Measure | Result |
| --- | --- |
| RTK Fixed availability | **100 %** (21,600 of 21,600 one-second epochs) |
| Horizontal precision (vs 6-hour mean) | RMS **2.9 mm** · median 2.4 mm · 95 % 5.0 mm · max 16.1 mm |
| Vertical precision (vs 6-hour mean) | RMS **7.1 mm** · 95 % 10.8 mm · one ~6-minute excursion to −57.5 mm |
| Satellites used | 33–40 (median 38), about 50 tracked |
| Geometry | PDOP 0.96 average (0.82–1.18) |
| Correction age | 1–2 s throughout |
| Corrections | 267,828 RTCM messages, all accepted |
| Galileo OSNMA | Authenticating for 100 % of the session |
| RAIM | Passed in every epoch |
| AGC (RF gain) | 30–33 dB on every band, steady |
| RF interference | Detected on parts of L1 all session, suppressed by AIM+, no loss of fix |
| Position latency | 11.5 ms average |

> **Precision, not absolute accuracy.** All position figures are offsets from the receiver's own 6-hour mean. They show how stable the RTK position was, not how close it was to an independently surveyed point.

## Setup

- Receiver: **Eview HB56 (Septentrio mosaic-X5)**, firmware 4.16.0
- Antenna: one external multi-band GNSS antenna (model not recorded)
- Session: 1 December 2026, 18:00–24:00 GPS time, static, fixed site (coordinates withheld)
- Corrections: network RTK (VRS) over NTRIP, RTCM 3 MSM4 for GPS, GLONASS, Galileo, BeiDou and QZSS plus 1005 and 1033; virtual reference station ≈1.9 km away
- Logging: SBF at 1 Hz, 351 MB, no missing epochs, no CRC errors

## What we saw

- **Fixed from the first epoch to the last.** No float or stand-alone epochs in six hours.
- **One "fixed but off" event.** At about 23:25 GPS time the height dropped by up to 57.5 mm for roughly six minutes and came back, while the receiver still reported RTK Fixed with 34–40 satellites. Geometry, corrections and baseline did not change and AGC stayed flat. C/N0 fell by 1–2 dB on satellites all around the sky at the same second and recovered when the height did, so the most likely cause is something close to the antenna for a few minutes (nearby multipath), not interference.
- **Healthy signal levels.** Median C/N0 about 41–48 dB-Hz for most signals; wideband signals strongest (GPS L5 47, Galileo E5 AltBOC 48, QZSS L5 48 dB-Hz).

## Takeaways

1. **Quote RTK numbers as precision or accuracy, and say which.** A 6-hour mean is not a surveyed point.
2. **"RTK Fixed" does not mean every epoch is right.** For robots, landing drones or grading, add a jump/consistency check (e.g. against an IMU or odometry) on height, not just the fix flag.
3. **Log the health data with the position.** AGC, C/N0, correction age and OSNMA status are what let you explain an event like the one at 23:25.

## Eview receivers with the mosaic-X5

- **HB56 (mosaic-X5)** – RTK receiver with on-board SD logging (the unit in this test)
- **HB6 (mosaic-X5)** – compact RTK receiver for drones and robots
- **HB62 (mosaic-X5)** – rugged RTK base receiver

Want the raw log or help testing your own setup: **[sales@gnss-solutions.com](mailto:sales@gnss-solutions.com?subject=mosaic-X5%206-hour%20static%20test)**

---

<sub>Test data: Eview HB56 (Septentrio mosaic-X5 module) log of 1 December 2026, analysed by Eview and independently by the Eview FAE team with Septentrio RxTools. Module specifications: Septentrio. Septentrio and mosaic are trademarks of Septentrio NV. Eview GNSS is an independent manufacturer.</sub>
