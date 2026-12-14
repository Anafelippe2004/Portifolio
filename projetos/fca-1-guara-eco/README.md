# FCA-1 Guará ECO: Low-Consumption Aircraft Design

Academic project, Introduction to Aerospace Engineering (UFMG), 2026.
**Role:** wing aerodynamics, CG calculation and material trade-offs.

| Empty weight | Cruise fuel burn | Lift-to-drag ratio | Wing aspect ratio |
|---|---|---|---|
| **-19.7%** (516 to 414.34 kg) | **-50%** (50 to 25 L/h) | **28 to 33** (XFLR5, VLM2) | **7.01 to 9.56** |

![XFLR5 polars: original wing (red) vs extended wing (blue)](midia/xflr5-polars-original-vs-extended.png)
*XFLR5 VLM2 analysis: original wing (red) vs extended wing (blue), showing the increase in L/D.*

## Goal

Redesign a conventional light aircraft (the FCA-1 Guará, consuming about 50 L/h at cruise) to halve its fuel consumption through aerodynamic and structural changes, without compromising safety.

| Baseline parameter | Value |
|---|---|
| Wingspan | 8.40 m |
| Wing area | 10.08 m² |
| Aspect ratio | 7.01 |
| Maximum weight / empty weight / payload | 848 kg / 516 kg / 332 kg |
| Engine | Lycoming IO-320 (160 hp) |
| Cruise speed / stall speed (flaps) | 324 km/h / 95.6 km/h |
| Endurance / range | 12.5 h / 2080 km |

## My contribution

- Aerodynamic analysis and trade-off studies of the wing planform in XFLR5 (VLM2), increasing the aspect ratio from 7.01 to 9.56.
- Took part in selecting the fuselage structural material (Freijó wood replaced by spruce plywood).
- Calculated the CG for several loading configurations to keep the aircraft within safe limits (27% to 33% MAC).

## Technical approach

- Compared the polars of the original and the extended wing, confirming an L/D increase from 28 to 33.
- Estimated the trade-off between fixed and retractable landing gear (about +9% drag, about -24% weight).
- Evaluated several engine configurations. The Rotax 916 iSc was chosen over the Lycoming IO-320, which gave the roughly 50% fuel reduction and saved 44 kg.

![Extended wing geometry](midia/wing-geometry-xflr5.png)
*Proposed extended wing geometry (AR 9.56), modeled for aerodynamic analysis.*

## Results

- Empty weight reduced by 19.7% (516 to 414.34 kg).
- Cruise fuel consumption reduced by 50% (50 to 25 L/h), mainly due to the engine replacement.
- The resulting design is statically stable, with the CG within 27% to 33% MAC.

![Breguet range calculation](midia/breguet-range.png)
*Breguet range calculation for the ECO configuration (axes in Portuguese: Alcance = range, Velocidade = speed).*

## Skills

Aircraft conceptual design, aerodynamic analysis (XFLR5), trade-off studies, CG calculation, structural material selection, technical report writing.
