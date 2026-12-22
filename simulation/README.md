# Simulation files

`scissor_jack_static_structural.wbpz` is a complete **ANSYS Workbench 2021 R1** archive. It holds the geometry, mesh, setup and solved results. Use 2021 R1 or later.

## Opening the project

1. In Workbench, choose **File > Open** and select the `.wbpz` file.
2. Choose a folder to extract the project into.
3. Double-click **Results** in the Static Structural system to see the solved stresses.

The project's geometry source still points to a path on the original computer. The imported STEP file is included in the archive and is the same as `../cad/scissor_jack.STEP`, so relink to that file if you need to update the geometry.

## Setup

| | |
|---|---|
| Analysis | Static structural, linear elastic, one load step |
| Material | Structural Steel: E = 200 GPa, ν = 0.3, density 7850 kg/m³ |
| Bodies | 13 |
| Load | 10,000 N downward on the top plate |
| Support | Fixed support at the base |
| Contacts | 34 contact regions, all bonded |
| Total mass | 2.37 kg |

## Mesh

| | |
|---|---:|
| Element type | SOLID187 (10-node tetrahedra) |
| Nodes | 53,729 |
| Solid elements | 25,898 |
| Contact elements | 12,866 |

No mesh-refinement study was done.

## Results

| Quantity | Probe (MPa) | Model maximum (MPa) |
|---|---:|---:|
| Power screw, von Mises | 64.23 | 754.9 |
| Linkage arm, von Mises | 78.63 | 754.9 |
| Trunnion pin, maximum shear | 9.24 | 435.81 |

The maximum values come from the plot legends and cover the whole assembly, not the individual part.

## Difference from the report

The report mentions a symmetry constraint against lateral movement. The solver input contains only the fixed support and the 10,000 N force.
