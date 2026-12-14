# Aerodynamic Analysis (CFD): SAE Aerodesign Aircraft

Support role in a collaboration with the SAE Aerodesign team, 2025.
**Role:** CFD preprocessing, post-processing and interpretation of results.

| Lift, 30° flaps | Drag, 30° flaps | Lift, no flaps | Drag, no flaps |
|---|---|---|---|
| **102.4 N** (simulated) | **23.68 N** (simulated) | **80.13 N** (simulated) | **8.39 N** (simulated) |

![CFD pressure and velocity contours](midia/cfd-pressure-velocity.png)
*CFD post-processing: velocity streamlines and pressure contours around the aircraft, with and without flaps.*

## Goal

Validate the aerodynamic performance (lift and drag) of the semi-elliptical wing (Wortmann FX M2 airfoil) at different flight conditions, to improve stability and payload capacity.

## My contribution

- Preprocessing of the CAD model for CFD (geometry cleaning and creation of the fluid domain).
- Analysis of pressure and velocity contours to find regions of flow separation, high drag and wing-tip vortices.
- Took part in the design review meeting, suggesting aerodynamic improvements based on the simulation results.

## Technical approach

- Collaborated on the CFD simulations (100,000 iterations at 10 m/s and 10° angle of attack, with and without 30° flaps) and compared the results with the preliminary XFLR5 (VLM2) data.
- Interpreted the results to validate the interaction between the flaps and the horizontal tail (downwash effect).

## Results

- With flaps: lift 102.4 N and drag 23.68 N. Without flaps: lift 80.13 N and drag 8.39 N.
- Calculated from these values, the flaps add about 28% lift at the cost of about 2.8 times the drag.
- The analysis revealed a low-speed zone at the tail root caused by the flap deployment, allowing the team to adjust the design for the final competition.

## Skills

CAD preparation for CFD, computational fluid dynamics (ANSYS Fluent / Fluid Scenario), interpretation of pressure and velocity contours, flow separation analysis, XFLR5.
