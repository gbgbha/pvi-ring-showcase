[Overview](../) · [Ring](../pvi-hardware-design/) · **Imaging & human study** · [Digital twin](../pvi-s4l/) · [Machine learning](../pvi-ml/)

# pvi: imaging library and human-study pipeline

This repo holds two things:

1. A finite-element library that turns 32 boundary measurements into a conductivity image.
2. The pipeline that turned recordings from 96 subjects into training data.

*About 240 MATLAB files and 18 notebooks in the original. The code is not included; the folders show the original layout.*

## Imaging library

![Data acquisition and reconstruction pipeline](_figures/solver_flowchart.png)

I wrote the library from scratch in MATLAB and validated it against EIDORS. Collaborators then ported it to Python with a real-time acquisition interface. It has three modules:

**Meshing.** It builds triangular meshes that follow the ring's inner wall, one for each of the 19 ring sizes. Sparse connectivity matrices supply three operations: the Laplacian used for regularization, the coarse-to-fine map used for mesh refinement, and rasterization to 40 × 40 images for the ML models.

**Forward.** It implements the complete electrode model with first-order elements. One linear solve gives every electrode voltage:

```math
F(\boldsymbol\sigma) = \mathbf{M}\,\mathbf{A}_{\boldsymbol\sigma}^{-1}\,\mathbf{Q}\,I
```

**Inverse.** It uses one-step Gauss–Newton difference imaging with a Laplacian prior. Reciprocity gives the Jacobian from two forward solves instead of finite differences. A dual mesh avoids the "inverse crime": the forward problem runs on a fine mesh and the reconstruction on a coarse one.

```math
\Delta\boldsymbol\sigma = \left(\mathbf{J}^\top\mathbf{J} + \lambda^2\mathbf{L}^\top\mathbf{L}\right)^{-1}\mathbf{J}^\top\left(\Delta\mathbf{V} - \Delta F\right)
```

| One mesh for each ring size, conforming to the ring | Rasterization test: triangles clipped against pixels (Sutherland–Hodgman) |
|:---:|:---:|
| <img src="_figures/mesh_collection.png" width="430"> | <img src="_figures/mesh2img_test.gif" width="300"> |

### Validation

| Test | Reference | Agreement |
|---|---|---|
| Forward solution on a resistor model | Closed-form solution | RMSE 3.9 × 10⁻¹⁴ V |
| Jacobian on a 16-electrode disc | EIDORS | RMSE 7.5 × 10⁻²¹ V·m/S |
| Reconstruction of open horse-ventilation data (1,784 frames) | EIDORS | RMSE 37.2 nS/m |
| Reconstruction of synthetic data from the finger digital twin | Known conductivity waveform | r² ≥ 0.998 ([pvi-s4l](../pvi-s4l/#synthetic-data-for-the-solver)) |

<details>
<summary>Validation figures</summary>

![Forward validation](_figures/validation_forward.png)
![Inverse validation](_figures/validation_inverse.png)
![Effect of the regularization weight λ on a water-tank phantom](_figures/validation_tuning.png)

</details>

## Human study

### Electrodes

**Question:** a conductive-polymer coating (PEDOT) lowers contact impedance, but it adds a deposition step and a way for the electrodes to fail. Are plain gold-finished (ENIG) PCB electrodes good enough?

**Answer:** yes. At the 50 kHz imaging frequency, ENIG electrodes measure 13.3 kΩ against 8.8 kΩ for PEDOT, and they record similar pulse waveforms in vivo. The ring uses bare ENIG.

![Electrode characterization: SEM, impedance spectroscopy, cyclic voltammetry, in vivo signals](_figures/electrode_characterization.png)

### Protocol

96 subjects took part in the cross-sectional protocol (rest, Valsalva maneuver, cold pressor test), and 5 came back for 5 consecutive days. Each wore the ring on the index finger alongside a Finapres NOVA (finger-cuff BP and ECG). Color-Doppler ultrasound located the digital arteries.

![Enrollment, protocols and sensor placement](_figures/study_protocol.png)

<details>
<summary>Ultrasound of the digital arteries</summary>

![Ultrasound](_figures/ultrasounds.png)

</details>

### Aligning two unsynchronized systems

**Problem:** the ring records through a Sciospec EIT32 and BP comes from a Finapres NOVA. The two systems share no clock. On top of that, the NOVA periodically recalibrates its cuff, which corrupts stretches of the BP trace, so matching BP to the ring signal directly fails.

**Approach:** ECG and BP come from the same device, so I align the ring signal to the ECG instead:

1. Shift the ring's beat-to-beat intervals along the ECG R–R intervals and keep the shift with the lowest cost:

   ```math
   \mathcal{C}(k) = \alpha\sum_i\left(\mathrm{IBI}^{\mathrm{ECG}}_i - \mathrm{IBI}^{\mathrm{ring}(k)}_i\right)^2 + (1-\alpha)\sum_i\left(t^{\mathrm{ECG}}_i - t^{\mathrm{ring}(k)}_i\right)^2,\qquad \alpha = 0.7
   ```

2. Add the pulse arrival time: the mode of a kernel density estimate of the delays from ECG R-peaks to BP peaks.
3. Keep a human in the loop. A wrong shift would mislabel every beat in a trial, so the first run writes an alignment report and stops. The rerun applies only shifts that were verified or manually corrected.

```mermaid
flowchart LR
    RAW[(raw recordings)] --> S01[01 import & filter]
    S01 --> S02[02 align]
    S02 <-.->|verify / override| REP[alignment report]
    S02 --> S03[03 reconstruct & segment]
    S03 --> S04[04 quality masks]
    S04 --> H5[(HDF5 per subject & session)]
    H5 --> ML[[pvi-ml]]
```

![Signal processing pipeline](_figures/dsp_pipeline.png)

### Signal quality

The pipeline keeps a beat only if it passes every rule below. The two variation rules catch the segments corrupted by cuff recalibration.

| BP rule | Accepted |
|---|---|
| Diastolic | 40–110 mm Hg |
| Systolic | 90–190 mm Hg |
| Pulse pressure | 10–100 mm Hg |
| Heart rate | 30–200 bpm |
| Total variation | ≥ 40 mm Hg |
| Median beat-to-beat change | ≥ 0.1 mm Hg |

Ring beats are judged on the channel-averaged signal, so the rule does not depend on the reconstruction. A beat is rejected if:

- its Mahalanobis distance to the mean beat is more than 2 standard deviations above the average distance, or
- its systolic peak comes too late in the beat or more than 0.1 s from the BP peak.

### Output

Each subject and session becomes one HDF5 file. The tensors are stored column-major from MATLAB, with the intended shapes saved alongside so that Python reads them correctly.

```
<subject>_<session>_masked.h5
├── metadata     subject, session, number of beats N, beat length T = 50
├── data
│   ├── bp       (1, T·N)
│   ├── pviHP    high-pass part: img (40, 40, T·N), resistance and reactance (32, T·N)
│   └── pviLP    low-pass part:  same layout
├── masks        clean runs of 1, 5, 10 or 15 consecutive beats, as (start, end) pairs
├── shapes       intended tensor shapes
└── stats        beat duration, peak time
```

### What the data looks like

![Ensemble of all beats](_figures/ensemble.png)

![Valsalva maneuver: BP, pixel-averaged conductivity and image sequences](_figures/tracing_valsalva.png)

<details>
<summary>Dataset distributions</summary>

![Dataset features](_figures/dataset_features.png)

</details>

<!-- Demo videos: drag files from _videos/ into the GitHub web editor here to get inline players. -->

## Folder layout

```
pvi/
├── _design_specs/          ring geometry notebooks
├── data/                   local only
├── experiments/            DSP pipeline (steps 00–04), plotting
│   ├── eclab/              impedance spectroscopy and cyclic voltammetry processing
│   ├── api_communication/  Sciospec serial interface
│   └── _masking_conditions/
├── external_packages/      I/O classes for both devices, FEM and mesh tools, EIDORS, DistMesh
├── fem/                    solvers and validation scripts
├── sciospec_configs/       injection and measurement setups
├── _figures/
└── _videos/
```
