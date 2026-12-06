# 2-Stage Reduction Gearbox

Reduction gearbox for our 4WD SAE mBAJA all-terrain vehicle (Honda GX430 engine → CVT → this gearbox → full-time 4WD).

**Status:** designed and analysed, not yet built or tested.

## Sections

| Folder | What's inside |
|---|---|
| [Calculations](Calculations) | Python calculation script, step-by-step design log, calculation report (PDF) |
| [Computer Aided Design](Computer_Aided_Design) | STEP and SOLIDWORKS models, renders |
| [Finite Element Analysis](Finite_Element_Analysis) | FEA of the case and parts (in progress) |

## Design summary

| Item | Result |
|---|---|
| Layout | 2-stage spur gearbox, total 7.0 : 1. Output is a solid rear axle (no rear differential); front drive taken from the intermediate shaft through 1 : 1 bevels |
| Design input torque | 27.7 Nm × CVT 3.10 = 85.87 Nm (shock × 1.5 = 128.8 Nm) |
| Max input speed | 4176 rpm (3800 rpm governor ÷ 0.91) |
| Stage 1 | 19/49 teeth, module 3, 29 mm face width |
| Stage 2 | 23/62 teeth, module 3, 46 mm face width |
| Spur gear margins | Bending S_F ≥ 1.66, contact S_H 1.27, life 231 h (target 100 h) |
| Transfer bevels | 26/26, module 4, 20 mm face, life 257 h |
| Front crown pair | 23/62, module 3.5, 23 mm face, life 233 h |
| Shafts | Ø30 input, Ø35–40 intermediate, Ø40–50 axle, Ø35 transfer; DIN 5480 splines |
| Lubrication | 80W-90 GL-5, about 0.6 L; efficiency about 0.977; oil 68–78 °C |
| Case | 6061-T6 aluminium with steel bearing liners; about 28 kg (without front drive parts) |

## Method

- Spur gears: AGMA method (Shigley Ch. 14), carburized steel, Grade 1, quality Q8, Miner's-rule life over a 100 h duty cycle
- Bevel gears: ISO 10300 form
- Shafts: bending + torsion; bearings: L10 life from the duty cycle
- Load cases include a rock strike and a landing shock, not just steady driving

## Key design decision

Endurance comes first. Widening the spur gears from 26/41 mm to 29/46 mm raised gear life from **102 h to 231 h** and improved the rock-strike margin, for about 0.8 kg more mass.

## Open checks

- Bevel stress limits to be checked against Shigley Ch. 15 / AGMA values
- Bearing load ratings to be confirmed from the manufacturer's catalogue
- CG height, wheelbase and track are assumed; the turning check with both axles locked needs the real vehicle numbers
- FEA of the case not done yet

Feedback is welcome: please open an issue.

---
Piyush Bhattacharjee · Team Mech-Estremo Racing, NIT Agartala
