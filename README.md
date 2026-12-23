# Eview GNSS

**RTK and dual-antenna heading GNSS receivers powered by Septentrio modules.**

Eview GNSS Technology Ltd designs and manufactures high-precision GNSS receivers, smart antennas, OEM boards and GNSS antennas for drones and UAVs, robotics, precision agriculture, surveying and GIS, construction, mining and marine platforms. Founded in 2010.

[Website](https://gnss-solutions.com/) · [sales@gnss-solutions.com](mailto:sales@gnss-solutions.com) · [YouTube](https://www.youtube.com/@EviewGNSS) · [LinkedIn](https://www.linkedin.com/company/gnss-solutions1)

---

## Product range by Septentrio module

| Septentrio module  | Eview products                                                                                                                      | Highlights                                         |
| ------------------ | ----------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------- |
| **mosaic-G5**      | HBEV322 / HBEV11 RTK smart antennas, HB50, HB51, HB52 receivers; dual-antenna heading on HB50H, HB51, HB52H; G5P3H evaluation board | Quad-band, ultra-compact, low power; Galileo OSNMA |
| **mosaic-X5**      | HB6, HB56, HB62 base receiver                                                                                                       | All bands, up to 100 Hz; Galileo OSNMA             |
| **mosaic-H**       | HB6 Pro, HB56H                                                                                                                      | Dual-antenna heading, 0.15° at 1 m baseline        |
| **AsteRx-m3 Pro+** | HB10 receiver, HB59 OEM board                                                                                                       | Up to 100 Hz, low latency, dual-antenna heading    |
| **GNSS antennas**  | EV108, EV210, EV220, EV226, EV288                                                                                                   | Multi-band survey and UAV antennas                 |

**RTK accuracy (Septentrio specification):** 0.6 cm + 0.5 ppm horizontal, 1 cm + 1 ppm vertical.
**Interference mitigation:** Septentrio AIM+ on all receivers.

Module overview: [gnss-solutions.com/technology](https://gnss-solutions.com/technology/)

---

## Integration

Eview receivers output **Septentrio SBF** and **NMEA** and work with the existing open-source Septentrio drivers:

- **ArduPilot** – `GPS1_TYPE = 10` (SBF) or `26` (SBF dual-antenna heading)
- **PX4** – Septentrio driver (`SEP_PORT1_CFG`)
- **ROS 2** – [`septentrio_gnss_driver`](https://github.com/septentrio-gnss/septentrio_gnss_driver)

Configuration examples: **[ardupilot-config-examples](https://github.com/Eviewgnss/ardupilot-config-examples)** (ArduPilot parameters for HB6, HB52, HBEV322, HB6 Pro and HB10). PX4 and ROS 2 examples coming next.

---
## Field tests

Real-world results from our FAE team, measured from raw SBF logs:

| Date | Test | Result |
| --- | --- | --- |
| Dec 2026 | [mosaic-X5 RTK precision over a 6-hour static session (HB56)](field-tests/2026-12-mosaic-x5-rtk-6-hour-static-test.md) | 100 % RTK Fixed (21,600/21,600 epochs), 2.9 mm horizontal / 7.1 mm vertical RMS vs 6-h mean, one 57.5 mm "fixed" height excursion |
| Dec 2026 | [RTK fix rate under tree canopy and in an urban canyon (mosaic-G5 P3)](field-tests/2026-12-rtk-tree-canopy-urban-canyon-mosaic-g5-p3.md) | 98.68 % fixed under canopy, 45.74 % in an urban canyon (Loose mode) |

---

## Latest guides and videos

| Topic | Article | Video |
| --- | --- | --- |
| mosaic-X5 not getting RTK Fixed? Step-by-step troubleshooting guide (checks, commands, error codes) | [Article](https://gnss-solutions.com/mosaic-x5-not-getting-rtk-fixed/?utm_source=github&utm_medium=referral&utm_campaign=profile_readme) | – |
| mosaic-X5 RTK accuracy: 6-hour static test results (HB56, own field test) | [Article](https://gnss-solutions.com/mosaic-x5-rtk-accuracy-6-hour-static-test/?utm_source=github&utm_medium=referral&utm_campaign=profile_readme) | – |
| RTK under tree canopy and in an urban canyon (mosaic-G5 P3, FAE field test) | [Article](https://gnss-solutions.com/rtk-tree-canopy-urban-canyon-fix-rate-mosaic-g5-p3/?utm_source=github&utm_medium=referral&utm_campaign=profile_readme) | [YouTube](https://youtu.be/4ENjRzrq17s) |
| Septentrio receiver health check: firmware, AGC gain and fix status | [Article](https://gnss-solutions.com/septentrio-receiver-health-check-firmware-agc-status/?utm_source=github&utm_medium=referral&utm_campaign=profile_readme) | – |
| SBF Analyzer Front End Gain (AGC): find antenna or interference problems | [Article](https://gnss-solutions.com/sbf-analyzer-verify-file-contents-front-end-gain/?utm_source=github&utm_medium=referral&utm_campaign=profile_readme) | [YouTube](https://youtu.be/36Kgk98hFuA) |
| HB56 (mosaic-X5) + ROS 2 Jazzy: RTK GPS waypoint navigation with Nav2 | [Article](https://gnss-solutions.com/hb56-ros-2-rtk-gps-waypoint-navigation-nav2/?utm_source=github&utm_medium=referral&utm_campaign=profile_readme) | – |
| mosaic-X5 standalone vs SBAS accuracy: 30-minute test data (Septentrio data) | [Article](https://gnss-solutions.com/mosaic-x5-standalone-vs-sbas-accuracy-test/?utm_source=github&utm_medium=referral&utm_campaign=profile_readme) | – |
| Dual-antenna GNSS heading receivers compared | [Article](https://gnss-solutions.com/dual-antenna-gnss-heading-receivers-compared/?utm_source=github&utm_medium=referral&utm_campaign=profile_readme) | – |
| Setting up a reliable GNSS base station for RTK | [Article](https://gnss-solutions.com/rtk-base-station-setup-guide/?utm_source=github&utm_medium=referral&utm_campaign=profile_readme) | [YouTube](https://youtu.be/2aku8TTKrE4) |

More videos: [youtube.com/@EviewGNSS](https://www.youtube.com/@EviewGNSS)

---

## Datasheets, manuals and quotes

Datasheets and manuals are sent by email, and all products are quoted on request:
**[sales@gnss-solutions.com](mailto:sales@gnss-solutions.com?subject=Datasheet%20request)**

---

<sub>Eview GNSS is an independent manufacturer. Septentrio, mosaic and AsteRx are trademarks of Septentrio NV.
