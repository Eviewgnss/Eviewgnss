# Field test: RTK fix rate under tree canopy and in an urban canyon (Septentrio mosaic-G5 P3)

**Test date:** 1 December 2026 · **Data:** Eview FAE team field test report · **Published:** 2 December 2026

Full write-up with plots and video: **[RTK Under Tree Canopy and in an Urban Canyon: mosaic-G5 P3 Fix Rate Test](https://gnss-solutions.com/rtk-tree-canopy-urban-canyon-fix-rate-mosaic-g5-p3/?utm_source=github&utm_medium=referral&utm_campaign=field_tests)**
Video: [youtu.be/4ENjRzrq17s](https://youtu.be/4ENjRzrq17s)

## Summary

| Site | Mode | Epochs | RTK fix rate |
| --- | --- | ---: | ---: |
| 1 – roadside under continuous tree canopy | Loose | 154 | **98.68 %** |
| 1 – roadside under continuous tree canopy | Medium | 289 | **86.48 %** |
| 2 – urban canyon (alley between a building facade and a wall) | Loose | 95 | **45.74 %** |
| 2 – urban canyon (alley between a building facade and a wall) | Medium | 111 | **22.94 %** |

Same receiver, same antenna, same corrections. Only the ambiguity-resolution mode changed.

## Setup

- Receiver: RTK terminal built on the **Septentrio mosaic-G5 P3**, with its built-in all-constellation, multi-frequency antenna (no external antenna).
- Dynamic walking test, two sites, four runs, raw SBF logs throughout.
- Each epoch was classified from the receiver's own SBF log as fixed RTK, float RTK or stand-alone, and plotted on a plane with 10 m or 25 m rings as scale.
- Fix rate = fixed epochs ÷ total valid epochs over the whole run.

## Loose vs Medium

| Mode | What it does | Best for |
| --- | --- | --- |
| Loose | Relaxes the statistical test on the float solution: highest continuous fix rate | Robot navigation, vehicle tracking, inspection logging |
| Medium | Stricter residual and confidence checks; stays float rather than accept a doubtful fix | Survey points, control points, as-built records |

## What we saw

- **Site 1 (canopy):** both runs read as straight, continuous lines over more than 60 m. In Medium mode a few epochs under the densest canopy drop to float, and the fixed points that remain sit tighter on the walked line.
- **Site 2 (urban canyon):** with a strong reflecting facade on one side, Loose mode still held 45.74 % fixed. Every point, fixed or float, stayed on the alley centreline, with no false fixes jumping off the line.

## Takeaways

1. **Fix rate is a mode setting, not just a hardware score.** Always quote the mode with the number.
2. **The quality of the fixed points matters more than their count.** A wrong fix is worse than a missing one, because nothing downstream flags it.
3. **The antenna does half the work.** A multi-frequency, all-constellation antenna keeps the geometry usable when half the sky is gone.

## Eview receivers on the same module family

- **HB50 / HB50H** (mosaic-G5 P3 / P3H): lightweight RTK rover; HB50H adds dual-antenna heading.
- **HB51** (mosaic-G5 P3H): dual-antenna heading with a magnetometer fallback.
- **HB52 / HB52H** (mosaic-G5): ultralight single or dual-antenna builds.

Questions about a project: **[sales@gnss-solutions.com](mailto:sales@gnss-solutions.com?subject=mosaic-G5%20P3%20field%20test)**

---

<sub>Test data: Eview FAE team field test report (1 December 2026), Septentrio mosaic-G5 P3 engine with built-in multi-frequency antenna, as used in the Eview HB50, HB51 and HB52 family. Septentrio and mosaic are trademarks of Septentrio NV. Eview GNSS is an independent manufacturer.</sub>
