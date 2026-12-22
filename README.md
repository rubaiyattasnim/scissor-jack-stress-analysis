# Scissor Jack Stress Analysis

Structural analysis of a vehicle scissor jack under a 10 kN (about 1 ton) static load: SolidWorks model, hand calculations and an ANSYS Static Structural simulation.

Three load-carrying parts are checked by hand using machine design theory, then compared with the finite element model: the power screw, the linkage arms and the trunnion pins.

| CAD model | Mesh and applied load |
|---|---|
| ![CAD model of the scissor jack](figures/cad_assembly.png) | ![Finite element mesh with the 10 kN load](figures/fea_mesh_and_load.png) |

## Design parameters

| | |
|---|---|
| Load, W | 10,000 N, vertical, static |
| Lower arm angle, θ | 43° from horizontal |
| Power screw | 14 mm diameter, 13 mm mean diameter, 2 mm pitch, single square thread |
| Thread friction coefficient, μ | 0.15 |
| Trunnion pin | 20 mm diameter |
| Linkage arm | 145 mm between centers, folded U-channel: 38 mm web, 2 × 26.37 mm sides, 1 mm sheet |
| Material | Structural steel: E = 200 GPa, ν = 0.3, S<sub>y</sub> = 250 MPa, S<sub>sy</sub> = 0.577 S<sub>y</sub> = 144.25 MPa |

## Hand calculations

| Part | Force | Stress | Factor of safety |
|---|---|---|---:|
| Power screw (axial) | F = W / tan θ = 10,723 N | σ = F / A = 10,723 / 153.94 = 69.66 MPa | 3.59 |
| Linkage arm (axial) | F = W / (2 sin θ) = 7,331 N | σ = F / A = 7,331 / 90.74 = 80.79 MPa | 3.09 |
| Trunnion pin (double shear) | F = 7,331 N | τ = F / 2A = 7,331 / (2 × 314.16) = 11.66 MPa | 12.37 |

Torque needed to raise the load, excluding collar friction:

T = (F d<sub>m</sub> / 2) · (p + πμd<sub>m</sub>) / (πd<sub>m</sub> − μp) = **13.97 N·m**

## Comparison with FEA

The FEA values are probe readings taken away from the joints, so they can be compared with the average stresses above.

| Part | Theory (MPa) | FEA probe (MPa) | Difference |
|---|---:|---:|---:|
| Power screw, von Mises | 69.66 | 64.23 | 7.79% |
| Linkage arm, von Mises | 80.79 | 78.63 | 2.67% |
| Trunnion pin, maximum shear | 11.66 | 9.24 | 20.75% |

| Power screw | Linkage arm | Trunnion pin |
|---|---|---|
| ![Von Mises stress in the power screw](figures/stress_power_screw.png) | ![Von Mises stress in the linkage arm](figures/stress_linkage_arm.png) | ![Maximum shear stress in the trunnion pin](figures/shear_trunnion_pin.png) |

## Limitations

- **Peak stress is above yield.** The model's maximum von Mises stress is 754.9 MPa, against a yield strength of 250 MPa. The report treats the high values at the joints as numerical singularities, but no mesh-refinement study was done to confirm this. The factors of safety above apply to nominal stress only.
- The FEA comparison uses single-point probes, so it depends on where each probe is placed. The arm probe is close to the pin-hole end.
- All joints are bonded, which makes the assembly stiffer than one with real pins that can rotate.
- The screw is modeled without threads. Its hand calculation uses the full 14 mm diameter and leaves out thread-root stress and the torsion from the raising torque.
- Buckling of the arms was judged qualitatively, not calculated.
- Only one jack position (θ = 43°) is analyzed. Screw and arm forces rise as the jack is lowered.

This is a coursework analysis, not a verified design. Do not use it as a load rating.

## Repository layout

```
cad/          SolidWorks part and STEP export
simulation/   ANSYS Workbench archive, with setup notes
report/       Final course report and presentation
figures/      Images used in this README
```

See [simulation/README.md](simulation/README.md) for how to open the ANSYS project. The CAD part was made in SolidWorks 2022; the STEP file opens in any CAD program.

## Authors

Mohammed Jasim Uddin, Nayan Bala, Abiswker Das Ankon, Rubaiyat Tasnim Chowdhury and Tahsin Ahmed Ayon
Department of Mechanical Engineering, Bangladesh University of Engineering and Technology (BUET)

Project for ME 352: Machine Design Sessional, supervised by Muhammad Abdullah, Lecturer.

## Reference

R. G. Budynas and J. K. Nisbett, *Shigley's Mechanical Engineering Design*, McGraw-Hill.
