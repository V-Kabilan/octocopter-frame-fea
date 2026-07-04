# Octocopter Frame — Static Stress FEA

Coaxial octocopter drone frame designed for a 50 kg payload, with static-stress FEA validation performed in Autodesk Fusion 360.

## Overview

This project involved designing a coaxial octocopter frame during a CAD internship at Quetzalcoatl (a drone startup), and validating its structural integrity under simulated flight loads before fabrication.

## Design

- **CAD Software:** SolidWorks and Autodesk Fusion 360
- **Payload rating:** 50 kg
- **Materials:**
  - Aluminium alloy — center frame and cuboidal joints (Yield Strength: 572 MPa, E: 70 GPa)
  - Carbon fiber (aerospace-equivalent) — arms, frame rods, rotor hubs, and propellers (Yield Strength: 3000 MPa, E: 230 GPa)

## FEA Setup

- **Study type:** Static Stress
- **Software:** Autodesk Fusion 360
- **Mesh:** ~44,105 elements, ~83,621 nodes (parabolic solid mesh, curved element support)
- **Contacts:** Bonded contacts between arms, hub, cuboidal connectors, and frame (assumes perfect bonding — no bolt slip or adhesive failure modeled)
- **Loads (derived from rotor thrust calculations):**
  - Force: 490.5 N (payload weight, negative Z direction)
  - Pressures: 94 Pa (top rotors), 80 Pa (bottom rotors)
  - Moments: 6.5 N·m and 5.85 N·m about rotor axes

## Results

| Metric | Result |
|---|---|
| Minimum Safety Factor | 15 |
| Max Von Mises Stress | 3.87 MPa (vs. 572 MPa Al / 3000 MPa CFRP yield) |
| Max Displacement | 0.175 mm |
| Max Equivalent Strain | 3.08 × 10⁻⁵ (0.003%) |
| Max Contact Pressure | 2.804 MPa |

The frame withstands more than 15× the applied flight load with negligible deformation, confirming structural rigidity sufficient for stable flight under the specified payload conditions.

## Limitations

- Bonded contacts assume perfect rigid adhesion — does not capture bolt preload, slip, or adhesive failure
- Carbon fiber modeled isotropically as an equivalent homogeneous solid — ply-orientation and anisotropy effects are not captured
- Static load only — no dynamic loads, vibration, fatigue, or impact considered
- Mesh resolution is adequate for global accuracy but may need local refinement near stress risers (holes, joints)

## Repo Contents

- `FEA_Analysis_Summary.pdf` — condensed FEA results and interpretation
- `FEA_Study_Report.pdf` — full Fusion 360 simulation report (mesh, contacts, loads, detailed results)
- `model image.png` — CAD render of the coaxial octocopter frame
- `Assem1 v42.step` — CAD file of the Octocopter

## Author

Kabilan V — CAD Design Intern, Quetzalcoatl (Drone Startup), Jun–Sep 2025
