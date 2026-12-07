[Overview](../) · [Ring](../pvi-ring-prototype/) · [Imaging](../pvi-imaging/) · [Digital twin](../pvi-s4l/) · **DSP & human study** · [Machine learning](../pvi-ml/)

# pvi-dsp: human study and signal processing pipeline

This repo covers two things:

1. The human study that recorded the ring alongside reference BP and ECG.
2. The MATLAB pipeline that turned those recordings into beat-aligned, quality-checked tensors for [pvi-ml](../pvi-ml/).

*The code is not included; the folders show the original layout.*

## Human study

![Enrollment, protocols and sensor placement](_figures/study_protocol.png)

| | |
|---|---|
| **Cohort** | 99 consented and 3 withdrew. 96 completed the rest phase, 80 the Valsalva phase and 58 all three phases. 5 were recalled months later for 5 consecutive days. |
| **Cross-sectional protocol** | One 90-minute visit. Rest (45 min of 3–10 min trials), Valsalva (strain against a closed airway for 20 s), cold pressor (hand in ice water for 20 s), with 2-minute breaks between trials. |
| **Longitudinal protocol** | 40 minutes a day for 5 days; two Valsalva maneuvers per trial after at least 5 minutes of baseline. |
| **Ring** | Left index finger, proximal phalanx ([pvi-ring-prototype](../pvi-ring-prototype/)). Sciospec EIT32 at 50 kHz and 50 frames/s, skip-2 injection and skip-1 measurement, giving 32 channels. The sensitivity of this pattern is analyzed in [pvi-s4l](../pvi-s4l/#where-the-signal-comes-from). |
| **Reference** | Finapres NOVA: finger-cuff BP on the middle finger, reconstructed to brachial BP, plus 3-lead ECG on the same device |
| **Imaging** | B-mode and color-Doppler ultrasound of the digital arteries |

<details>
<summary>Ultrasound of the digital arteries</summary>

![Ultrasound](_figures/ultrasounds.png)

</details>

## Pipeline

96 subjects with up to 3 sessions each, two devices with no shared clock, and a BP cuff that periodically recalibrates. The pipeline has five stages. Each stage saves its output to disk, so any stage can be rerun alone, and a batch runner loops over subjects × sessions.

```mermaid
flowchart LR
    RAW[(raw recordings<br/>Sciospec + NOVA)] -.-> S00[00 quick look]
    RAW --> S01[01 import & filter]
    S01 -->|prep| S02[02 align]
    S02 <-.->|verify / override| REP[alignment report]
    S02 -->|aligned| S03[03 reconstruct & segment]
    IMG[[pvi-imaging<br/>solver + rasterizer]] --> S03
    S03 -->|segmented| S04[04 quality assessment]
    S04 --> H5[(HDF5 per subject × session)]
    H5 --> ML[[pvi-ml]]
```

### Stage 00: Quick look

This is a standalone sanity check of the most recent trial. It maps the 32 hardware channels to the ring's electrodes, plots raw resistance and reactance, reconstructs on a generic mesh, and shows the image next to the pixel-averaged signal. The elements that dominate the leading SVD mode are highlighted, the same region-of-interest idea validated on [synthetic data](../pvi-s4l/#synthetic-data-for-the-solver).

![Stages 01 and 02: filtering and alignment](_figures/dsp_pipeline_a.png)

### Stage 01: Import and filtering

| Signal | Processing |
|---|---|
| Ring (Sciospec) | All trials of a session; channel remapping; first second dropped; zero-phase 3rd-order Butterworth low-pass at 5 Hz |
| ECG and BP (NOVA) | Gaps filled by interpolation onto a 300 Hz grid; zero-phase 3rd-order Butterworth low-pass at 10 Hz |
| Synchronization | One sync mark per trial cuts the matching window out of the continuous NOVA record (±60 s margin) |
| Alignment helper | Ring channels band-passed at 0.9–5 Hz to remove drift and averaged into one signal, BioZ<sub>avg</sub>. Signals are resampled to their nominal rates (300 and 50 frames/s) with cubic interpolation for clean peak detection. |

BioZ<sub>avg</sub> is used only for alignment and quality assessment; the stored data keep all 32 channels.

### Stage 02: Alignment

**Problem:** the ring and the NOVA start at different times and drift apart. Matching the ring directly to BP fails because the NOVA's cuff recalibrations corrupt stretches of the BP trace.

**Approach:** ECG and BP come from the same device, so the ring is aligned to the ECG, and the ECG-to-BP delay is added back.

1. **Peak detection.** Peaks are zero crossings of the first derivative, constrained by:

   | | Minimum peak distance | Minimum prominence (1.5 s window) |
   |---|---|---|
   | ECG R-peaks | 0.5 s | 0.2 mV |
   | BP systolic peaks | 0.5 s | 10 mm Hg |
   | BioZ<sub>avg</sub> peaks | 0.5 s | 2 × MAD of the band-passed signal |

2. **Shift search.** Slide the ring's beat-to-beat intervals (IBI) along the ECG's and keep the shift *k* with the lowest cost. The cost combines interval error and peak-time error, both in seconds:

   ```math
   \mathcal{C}(k) = \alpha\sum_i\left(\mathrm{IBI}^{\mathrm{ECG}}_i - \mathrm{IBI}^{\mathrm{ring}(k)}_i\right)^2 + (1-\alpha)\sum_i\left(t^{\mathrm{ECG}}_i - t^{\mathrm{ring}(k)}_i\right)^2,\qquad \alpha = 0.7
   ```

   This combination proved more robust than pure interval matching (α = 1). Objectives on raw peak times and on differences of intervals are also implemented for comparison.

3. **Pulse arrival time.** The delay from each ECG R-peak to the following BP peak is collected, and its mode, from a Gaussian kernel density estimate, is added to the shift. The mode is robust to the occasional mismatched pair.

4. **Human in the loop.** A wrong shift would mislabel every beat in the trial. So the first run writes a report (shift, peaks, a flag when the ring's intervals are more than twice as variable as the ECG's) and stops. A reviewer verifies each trial or overrides it, with either a time shift or a pair of matching beat indices. The rerun applies only the reviewed shifts, and the peak parameters from the report are reused on later runs.

![Stages 03 and 04: reconstruction, segmentation and quality assessment](_figures/dsp_pipeline_b.png)

### Stage 03: Reconstruction and segmentation

1. **Reconstruct.** Every frame goes through the [pvi-imaging](../pvi-imaging/) solver. The [rasterizer](../pvi-imaging/#rasterization) then turns each recording into a 40 × 40 image sequence with one sparse product.
2. **Decompose.** A 100-frame (2 s) moving average splits each image sequence, and each BioZ channel, into a low-pass part (drift, slow trends) and a high-pass part (the pulse). The two are modeled separately downstream.
3. **Segment.** Beats are cut at the BP diastolic points. The same boundaries are applied to the images and the BioZ, so every BP beat has exactly one matching ring beat.
4. **Resample.** Every beat is interpolated to 50 points (cubic), giving fixed-size tensors regardless of heart rate.

### Stage 04: Quality assessment

A beat is kept only if both its BP and its ring signal pass.

| BP rule | Accepted | Catches |
|---|---|---|
| Diastolic | 40–110 mm Hg | Implausible values |
| Systolic | 90–190 mm Hg | Implausible values |
| Pulse pressure | 10–100 mm Hg | Damped or clipped beats |
| Heart rate | 30–200 bpm | Missed or doubled peaks |
| Total variation within a beat | ≥ 40 mm Hg | Cuff recalibration (flat segments) |
| Median beat-to-beat change | ≥ 0.1 mm Hg | Cuff recalibration |

The ring signal is judged on BioZ<sub>avg</sub>, not on the images, so the quality labels don't depend on reconstruction choices. A beat is rejected if:

- its **Mahalanobis distance** to the mean beat is more than 2 standard deviations above the average distance (a morphology outlier),
- its **systolic peak** comes after the 15th of 50 samples, or
- it peaks more than **0.1 s** away from the matching BP peak.

The result is stored as masks of runs of 1, 5, 10 or 15 consecutive clean beats, as (start, end) pairs. [pvi-ml](../pvi-ml/#leakage-free-partition) builds its 5-beat input windows from these masks.

### Output

Each subject and session becomes one HDF5 file. MATLAB writes column-major arrays, so the intended shapes are stored alongside and Python reads the tensors correctly.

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

## What the data looks like

| | |
|---|---|
| **Cross-sectional cohort** | 40 male and 56 female; age 28.3 ± 8.8 years; BMI 23.7 ± 3.6 kg/m² |
| **BP** | Systolic 128.6 ± 15.2 mm Hg, diastolic 82.4 ± 11.0 mm Hg, heart rate 74.1 ± 12.8 bpm |
| **Ring, peak-to-peak** | Impedance 6.2 ± 4.8 mΩ, conductivity 9.6 ± 7.0 mS/m |

The ring's high-pass beats have the shape of a BP pulse: a systolic peak, a clear dicrotic notch and a subtle second reflection.

![Ensemble of all beats](_figures/ensemble.png)

During a Valsalva maneuver, the pixel-averaged conductivity follows BP through the strain and recovery phases. In the high-pass images the pulse sits on the palm side of the finger, where the digital arteries are. The low-pass images put the slow drift at the center, where the reconstruction cannot localize it.

![Valsalva maneuver: BP, pixel-averaged conductivity and image sequences](_figures/tracing_valsalva.png)

<details>
<summary>Dataset distributions (train/test, holdout, longitudinal)</summary>

![Dataset features](_figures/dataset_features.png)

</details>

<!-- Demo videos: drag files from _videos/ into the GitHub web editor here to get inline players. -->

## Folder layout

```
pvi-dsp/
├── experiments/            pipeline stages 00–04, batch runner, plotting
│   ├── api_communication/  Sciospec serial interface
│   └── _masking_conditions/
├── external_packages/      device I/O (Sciospec, NOVA), signal operations, alignment, segmentation, masking, pipeline config
├── sciospec_configs/       injection and measurement setups
├── _figures/
└── _videos/
```
