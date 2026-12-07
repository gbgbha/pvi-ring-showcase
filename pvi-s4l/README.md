[Overview](../) · [Ring](../pvi-ring-prototype/) · [Imaging](../pvi-imaging/) · **Digital twin** · [DSP & human study](../pvi-dsp/) · [Machine learning](../pvi-ml/)

# pvi-s4l: a digital twin of the finger, automated

These are electro-quasistatic simulations of an anatomical finger (IT'IS *Fats* v3.1) wearing a ring at the proximal phalanx. The electrodes are rectangular patches laid out like the [ring prototype](../pvi-ring-prototype/), with 8 or 16 of them, modeled as perfect conductors at 50 kHz. The simulations serve three purposes:

1. Generate synthetic data with known ground truth for the [imaging solver](../pvi-imaging/).
2. Show how current spreads through the finger.
3. Work out which tissues the measured impedance comes from, for the electrode pattern used in the [human study](../pvi-dsp/).

![Finger phantom and synthetic-data workflow](_figures/eqs_setup.png)

*Python runs inside Sim4Life's scripting environment; MATLAB does the post-processing. The code is not included.*

## Automating Sim4Life

**Problem:** each simulation covers one injection pair at one blood-conductivity value. Covering a cardiac cycle (100 conductivity values) for every injection pair takes 3,200 simulations with 8 electrodes and 12,800 with 16. Sim4Life is built around its GUI.

**Approach:** split the scripting into a builder, a scheduler, an analyzer, a logger and a visualizer. The simulation name is the interface between them. MATLAB parses blood conductivity, frequency and electrode pair back out of names like `s0.708000_f50kHz_e0102`, so no separate database is needed.

```mermaid
flowchart LR
    SIG[(blood σ waveform)] -.-> SCH
    subgraph Sim4Life scripting
        SCH[scheduler<br/>loops over σ × pairs] --> MK[builder<br/>materials · boundaries · grid]
        MK --> RUN[voxelize + solve]
        RUN --> AN[analyzer<br/>fields · electrode V and I]
        AN --> LOG[logger]
        AN --> VIS[visualizer<br/>iso-surfaces + screenshots]
        RUN --> EXP[field export<br/>per tissue]
    end
    LOG --> CSV[(info / params / results CSV)]
    VIS --> PNG[(screenshots)]
    EXP --> MAT[(.mat fields)]
    CSV --> W1[synthetic data]
    PNG --> W2[isopotential lines]
    CSV --> W3[sensitivity & tissue attribution]
    MAT --> W3
```

```text
for batch in 1..10:                              # 10 conductivity values per project file
    for σ in blood_conductivity[batch]:
        for (h, l) in injection_pairs(skip = 2):
            add_simulation(σ, pair = (h, l), name = f"s{σ}_f50kHz_e{h:02}{l:02}")
    voxelize_all();  solve_all()                 # 8 processes each, one after another
    log(info, params, results)                   # one CSV row per simulation, keyed by name
```

Simulations run: 2,400 for the synthetic dataset (skip-2 injection) and 160 for field visualization (every injection pair).

## Synthetic data for the solver

**Problem:** nobody can measure the true conductivity inside a living finger, so the imaging solver can't be validated in vivo.

**Approach:**

1. Drive the artery conductivity in the twin with a waveform from a multiphysics BP model.
2. Simulate the measurements (skip-2 injection, skip-1 measurement) and reconstruct them with the [pvi-imaging](../pvi-imaging/#inverse-solver) solver.
3. Find the arteries without supervision, using the rank-1 SVD of the reconstruction.

```text
C  ≈ s₁ a₁ b₁ᵀ                 # C: conductivity, elements × time
k  = C b₁                      # how strongly each element follows the dominant temporal mode
ROI = elements with the largest k
```

![Reconstruction of synthetic data with 8 and 16 electrodes](_figures/eqs_synthetic.png)

Both rings recover the waveform with r² ≥ 0.998. Only the 16-electrode ring places the change at the two digital arteries. The [quick-look stage](../pvi-dsp/#stage-00-quick-look) of the human-study pipeline uses the same idea to highlight the most pulsatile elements.

## Isopotential lines from screenshots

**Problem:** Sim4Life draws iso-lines as hairlines that disappear in an exported image. 160 injection pairs needed publication-quality line drawings.

**Approach:** let Sim4Life render, then rebuild the lines in MATLAB:

| 1 · Screenshot | 2 · Crop | 3 · Extract and thicken | 4 · Fuse |
|:---:|:---:|:---:|:---:|
| <img src="_figures/iso_step1_screenshot.png" width="260"> | <img src="_figures/iso_step2_cropped.png" width="160"> | <img src="_figures/iso_step3_lines.png" width="160"> | <img src="_figures/iso_step4_fused.png" width="160"> |

- **Lines that end on electrodes.** I draw iso-*surfaces* at exactly the electrode potentials and cut them with a cross-section plane. The electrodes are equipotential, so every line terminates on one.
- **Pixel alignment.** A pure-magenta frame (255, 0, 255) in the scene is the crop marker, and a camera view saved to file keeps every capture aligned with the tissue reference.
- **Line extraction.** Threshold, drop specks under 15 px, dilate with a disk, then draw onto the reference faded to 50 %.
- **Montage.** Tile the images into a grid of skip pattern × injection pair. Labels are exported as vectors for the final layout.

![Isopotential lines, 8 electrodes](_figures/isopotentials_8e.png)

<details>
<summary>16 electrodes</summary>

![Isopotential lines, 16 electrodes](_figures/isopotentials_16e.png)

</details>

## Where the signal comes from

**Question:** which tissues does an injection–measurement pair actually "see"? The three configurations analyzed here pair skip-2 injection with skip-1 measurement on 8 electrodes, the same pattern used in the [human study](../pvi-dsp/#human-study).

**Approach:** combine the lead field (injection pair *p*) and the reciprocal field (measurement pair *q*) into a sensitivity map *S*. Dividing by the local admittivity γ gives the volume impedance density ψ, which sums over voxels to the measured impedance:

```math
S^{(p,q)} = \frac{\langle \mathbf{J}^{(p)}, \mathbf{J}^{(q)} \rangle}{I^{(p)} I^{(q)}}, \qquad
\psi^{(p,q)} = \frac{S^{(p,q)}}{\gamma}, \qquad
Z^{(p,q)} = \sum_k \psi^{(p,q)}_k\,\lvert\omega_k\rvert
```

Restricting the sum to one tissue gives that tissue's share of the impedance. The **penetration region** is the smallest set of voxels that holds 95 % of the impedance:

```text
dZ     = |ψ| · |ω|                        # impedance content per voxel
order  = argsort(dZ, descending)
region = order[ : first k where cumsum(dZ[order]) ≥ 0.95 · sum(dZ) ]
```

![Sensitivity and 3D impedance density, palmar configuration](_figures/sensitivity_config2.png)

The 3D renderings are built in layers:

- The skin shell and arteries come from the boundary of each tissue's field support, found with a discrete Laplacian.
- The electrodes are the voxels at the extreme potentials.
- The 95 % region is drawn in dB, with opacity proportional to magnitude.
- The scene is rendered from 7 fixed camera angles so that every configuration is framed the same way.

| Tissue contribution for three configurations | |
|:---:|---|
| <img src="_figures/vid_contribution.png" width="520"> | Subcutaneous fat dominates (32–93 % of \|Z\|). The arteries contribute 0.3 % when both electrode pairs are on the back and sides of the finger, and 5.8 % when both are on the palm side. |

<details>
<summary>Other configurations</summary>

![Configuration 1: back and sides of the finger](_figures/sensitivity_config1.png)
![Configuration 3: opposite sides](_figures/sensitivity_config3.png)

</details>

## Folder layout

```
pvi-s4l/
├── python/        Sim4Life scripting: builder, scheduler, analyzer, logger, visualizer, field export
├── MATLAB/        post-processing: synthetic data, isopotential montages, sensitivity and 3D rendering
│   └── vid/       earlier class-based version, kept for reference
├── _figures/
└── _videos/
```
