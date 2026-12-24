# Monkey Bar Structure: Design and FEA

A modular steel monkey bar for six school-age children (540 lb total, 6 × 90 lb), designed as a
parametric SolidWorks assembly, checked with hand calculations, and validated in ANSYS Workbench.

![Monkey bar assembly](images/assembly.png)

## Summary
- Checked **10 load cases by hand**: rail and rung bending, deflection, post compression and
  buckling, and bolt shear
- Ran **ANSYS Workbench (Static Structural)** on the two worst cases using the real CAD geometry
- Mesh convergence: results changed by **under 2%** between the last two meshes
- FEA matched hand calculations within **0.3–6.6%**, except rung stress, which was **31.5% lower**
  because the rung ends are partly fixed to the rails
- Factor of safety ranged from **1.9 (rungs) to 8 (steps)** against a 3–5 target, so I proposed
  new pipe and wall sizes to balance the design

## Structure
- Two climbing ladders (24 in wide) joined by an overhead ladder spanning 104 in
- Overhead rails: Ø1.90 × Ø1.61 in pipe. Rungs: Ø1.03 × Ø0.80 in pipe (inside the 0.95–1.55 in grip range)
- Steps: 1.32 in square tube, 0.16 in wall, bolted through end tabs
- Material: plain carbon steel (E = 30.458 × 10⁶ psi, yield 31,995 psi)

## Worst Cases Analyzed in FEA
| Case | Load | Supports | Mesh |
|---|---|---|---|
| WC1: Step | 2 children (180 lb) at midspan of top step | Cylindrical supports at bolt holes (pinned + roller) | Quadratic tets, 0.15 → 0.07 in |
| WC2: Overhead ladder | 3 children (270 lb): (1) at rail midspan, (2) on rung 4 | Remote displacements at socket bolt holes, gravity on | Quadratic tets, 0.50 → 0.30 in |

![WC2 deflection](images/wc2_deflection.png)

## Hand Calculation vs FEA
| Case | Quantity | Hand calc | FEA | Difference |
|---|---|---|---|---|
| WC1: Step | Stress | 4,202 psi | 4,016 psi | 4.4% |
| | Deflection | 0.0100 in | 0.00934 in | 6.6% |
| WC2: Rail midspan | Stress | 12,089 psi | 12,173 psi | 0.7% |
| | Deflection | 0.386 in | 0.387 in | 0.3% |
| WC2: Rung 4 | Stress | 23,754 psi | 16,262 psi | 31.5% (partial end fixity) |
| | Deflection | 0.450 in | 0.421 in | 6.5% |

**Why the rung was different:** the hand calculation treated the rung as pinned at both ends.
In the real part, the rung is joined to the rails, which partly restrain its rotation, so the
FEA stress falls between the pinned and fixed-end values. The peak stress at the bolt holes kept
rising with mesh refinement, which is a singularity from modeling the bolts as rigid, so it was
not used for design.

## Proposed Changes
| Member | Current FOS | Proposed change | Estimated new FOS |
|---|---|---|---|
| Steps | 8 | Reduce wall from 0.16 to 0.065 in | about 4.0 |
| Rails | 2.6 | 1-1/2 in Schedule 80 pipe (same 1.90 in OD) | about 3.3 |
| Rungs | 1.9 | 1 in Schedule 40 pipe (Ø1.315 in) | about 3.8 |
| Posts | 5.8 | Reduce wall from 0.10 to 0.083 in | about 5.0 |

New sizes are estimates and need to be verified with a final analysis.

## Files
- `report/` full analysis report (PDF)
- `cad/` SolidWorks model (STEP)
- `images/` CAD render and FEA results

## Tools
SolidWorks · ANSYS Workbench (Static Structural) · Hand calculations (beam and column theory)
