# SAE Aerodesign: Structures Manager

PUC Minas LoadMaster Aerodesign Team (Micro Class), 2024-2026.
**Role:** lightweight structural sizing, prototyping and validation of a radio-controlled aircraft.

| Wing spar static test | Stress limit | Landing gear | Payload |
|---|---|---|---|
| **18 kg**, passed (tested) | **35 MPa** allowable, stresses stayed below | **Safety factor 3** | **15 kg** at MTOW 196.13 N |

![FEA stress analysis of the wing structure](midia/fea-wing-structure.png)
*FEA (von Mises) stress analysis of the micro-class aircraft wing structure.*

## Goal

Carry a 15 kg payload (MTOW 196.13 N) with the lowest possible structural weight. The structure had to withstand flight and landing loads without failure.

## My contribution

- Lightweight structural sizing of the wing and fuselage.
- Material selection based on strength-to-weight ratio (PLA, balsa, plywood, carbon fiber).
- Coordinated the manufacturing of the prototype and the validation testing (static load test on the wing spar).

## Technical approach

- FEA in SolidWorks and SIMSOLID with the von Mises criterion to find the high-stress regions.
- Designed the carbon fiber main spar (1.0 m long, 15.5 mm diameter) for the bending loads.
- Static load test on the wing with about 18 kg, checking that stresses stayed below the maximum allowable limit of 35 MPa.

## Results

- The structure passed the physical validation test with 18 kg, which confirms the FEA simulations.
- The aircraft completed all flights, proving the structural integrity of the design.
- The landing gear safety factor is 3.

| Parameter | Value |
|---|---|
| MTOW | 196.13 N |
| Wingspan | 1.6 m |
| Airfoil | Wortmann FX M2 |
| Spar material | Carbon fiber |
| Static test load | 18 kg |
| Landing gear safety factor | 3 |
| Max lift (CFD, with flaps) | 102.4 N (simulated at 10 m/s, 10° AoA) |

| Construction | Complete aircraft (CAD) |
|---|---|
| ![Prototype construction](midia/prototype-construction.png) | ![Aircraft CAD](midia/aircraft-cad.png) |

See also: [CFD aerodynamic analysis of this aircraft](../cfd-aerodynamic-analysis).

## Skills

Lightweight structural sizing, finite element analysis (SIMSOLID), prototype manufacturing (balsa, composites), static load testing, materials for aerospace, technical reporting.
