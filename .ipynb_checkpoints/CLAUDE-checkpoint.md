# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Numerical simulation of a Michelson interferometer using TEM00 Gaussian beam propagation. The entire codebase lives in a single Jupyter notebook: `Michelson_Simulator.ipynb`.

## Running the Notebook

```bash
jupyter notebook Michelson_Simulator.ipynb
# or
jupyter lab Michelson_Simulator.ipynb
```

Dependencies: `numpy`, `matplotlib`, `ipywidgets`. Install with:
```bash
pip install numpy matplotlib ipywidgets
```

## Architecture

The notebook is structured in a linear flow:

1. **Beam model** — `gaussian_tem00_propagated(X, Y, lam, w0, z, ...)`: core function computing the complex E-field of a TEM00 Gaussian beam at propagation distance `z`. Encodes amplitude falloff, wavefront curvature, Gouy phase, tilt phase ramps, and an arbitrary global phase `phi0`.

2. **Global grid & defaults** — defines the detector coordinate meshgrid (`X`, `Y`), physical defaults (`lam=689e-9 m`, `w0=0.30e-3 m`), and a circular ROI mask used as a photodiode proxy.

3. **Reference intensity scale** — computes `VMAX` from a perfectly aligned, zero-displacement configuration to normalize display scaling.

4. **`simulate_and_plot`** — interactive simulation on the wide physics grid (configurable via `ipywidgets.interact`). Plots intensity in mm coordinates and prints ROI mean intensity.

5. **Camera model** — uses specs from `docs/HT-SUA33GM-T1V-C Datasheet-EN_V24.11.19.pdf` (640×480, 4 µm pixels). `simulate_camera_view` computes fields on a camera-matched grid with optional oversampling (`CAM_OS`), then pixel-integrates via `block_average`. `to_uint8` applies fixed ADC-range scaling for 8-bit display.

6. **Full interactive camera widget** — `simulate_and_plot_camera` wired to a manual `widgets.interactive_output` panel with sliders for arm lengths (L1, L2), transverse offsets (dx, dy), tilts, mirror displacement (nm), and ADC scaling.

## Key Physical Parameters

| Parameter | Default | Meaning |
|-----------|---------|---------|
| `lam` | 689 nm | Laser wavelength |
| `w0` | 0.30 mm | Beam waist radius at z=0 |
| `mirror_round_trip` | True | Use `2k·dL` phase (Michelson reflection) |
| `CAM_OS` | 1 | Oversampling factor (increase for sub-pixel accuracy, slower) |
