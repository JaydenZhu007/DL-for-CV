# Real-to-Sim Twin

**Date of submission:** December 2026

A sim-ready OpenUSD twin of a Colgate toothpaste box, built from one phone video. See `submission.md` for the object, the Drive link, fallbacks and the shortfalls section.

## Contents

- `01_capture_and_poses_fixed (1).ipynb`: stage 1, camera poses with COLMAP, metric scale from the ChArUco board
- `Copy_of_02_masks.ipynb`: stage 2, object masks with SAM 2
- `Copy_of_03_geometry.ipynb`: stage 3, 3DGS and 2DGS splats, TSDF fusion into a watertight mesh
- `Copy_of_04_materials.ipynb`: stage 4, UV unwrap, Marigold-IID materials, texture bake
- `Copy_of_04b_inverse_rendering.ipynb`: stage 4b, maps and light refined by differentiable rendering
- `Copy_of_05_physics.ipynb`: stage 5, convex pieces, mass, inertia, friction, balance point
- `Copy_of_06_export_and_qa.ipynb`: stage 6, USD export, Newton drop and ramp tests, scorecards
- `scorecard_appearance.json` and `scorecard_behavior.json`: the two scorecards from stage 6
- `submission.md`

## How to run the notebooks

1. Open each notebook in Google Colab.
2. Set the runtime: CPU for stages 1 and 5, T4 GPU for stages 2, 3, 4, 4b and 6.
3. In the first cell, set `OBJECT = "toothpaste"`. The notebooks read and write `MyDrive/real-to-sim-twin/toothpaste/` in Google Drive.
4. The `capture/` folder there must hold the video, `board.json`, `physical.json`, `second_light.jpg` and `second_light.json`.
5. Run the stages in order (1, 2, 3, 4, 4b, 5, 6) with Runtime > Run all. In stage 5, `END_SIGN = 1` (the blue end of the box is the + end of the long axis).

All outputs in these notebooks are saved from the runs that produced the submitted results.
