# A wearable smart ring for hemodynamic imaging and blood pressure monitoring

**Gia-Bao Ha** · PhD in Electrical and Computer Engineering, University of Utah, 2026 · Advisor: Benjamin Sanchez Terrones.

> [!NOTE]
> This repo is a showcase of my PhD project, re-arranged in the order that matches the research chronology and the thesis narrative.
> The repo walks through the project with its figures, along with the engineering problems I solved along the way. Each folder mirrors one of the original repos, but their code is not included. The code lives in the lab's private repositories.

## Thesis abstract
> Peripheral arterial disease (PAD) is an indicator of atherosclerosis and represents a global health crisis. Atherosclerotic plaques restrict blood flow to the limbs, leading to severe complications such as tissue damage and loss of function. Clinical imaging modalities provide high-fidelity visualization of the vasculature but are impractical for ambulatory use, while most wearable devices are limited to single-modality sensing and lack spatial information. Electrical bioimpedance (BioZ) can bridge this gap by enabling rapid spatial imaging sensitive to hemodynamic changes, while being compatible with wearable implementation. This dissertation presents a wearable ring with BioZ sensing for imaging blood flow and monitoring blood pressure (BP) at the finger arteries, a key biomarker in the development of PAD.
>
> The ring measures 32 BioZ channels at the finger's circumference. A custom-built imaging algorithm transforms the BioZ data to sequences of conductivity images of the finger's cross section, reflecting the underlying spatiotemporal hemodynamic fluctuations. Deep neural network models were trained to estimate blood pressure (BP) from the conductivity images, enabling continuous BP monitoring. The technology was validated on N = 96 healthy subjects, achieving $r^2$ of 0.82 and 0.83, mean absolute error of 4.70 and 3.44 mm Hg for systolic and diastolic BP estimation, respectively; and average root-mean-square error of 4.27 mm Hg for full BP waveform reconstruction.
>
> The end-to-end development of this technology represents the convergence of mathematics, engineering, machine learning, and medicine. The main contributions include:
(1) a wearable ring with dry metal electrodes for low-impedance contact; (2) a coupled forward-inverse image reconstruction algorithm based on finite element method; (3) a dataset of synchronized BP and blood conductivity images; and (4) a multi-modal machine learning infrastructure for BP estimation. Collectively, these contributions advance the state of the art in wearable vascular monitoring, ultimately providing new clinical methods and a research framework for timely detection and management of PAD.

![Overview of the technology and scope of the project](_figures/tech_overview.png)

## At a glance

| | |
|---|---|
| **Sensor** | 3D-printed ring in 19 sizes with 8 gold-finished PCB electrodes; 32 channels at 50 kHz and 50 frames/s |
| **Imaging** | Finite-element forward and inverse solver, written in MATLAB and ported to Python for real-time use |
| **Simulation** | Digital twin of the finger in Sim4Life; 2,560 scripted electro-quasistatic simulations |
| **Human study** | 96 subjects in a cross-sectional study and 5 in a 5-day longitudinal study; ≈ 400 GB of data |
| **Machine learning** | 5 architectures × 2 inputs × 2 outputs; 1,960 trained models |
| **Best result** | r² ≈ 0.82–0.83; MAE 4.70 mm Hg (systolic) and 3.44 mm Hg (diastolic); waveform RMSE 4.27 mm Hg |

## Where to look

| Stage | Where |
|:---:|---|
| <img src="_figures/nav_sensor.png" width="380"> | [**pvi-ring-prototype**](pvi-ring-prototype/): ring housing, PCB electrodes and electrochemical characterization. |
| <img src="_figures/nav_imaging.png" width="380"> | [**pvi-imaging**](pvi-imaging/): finite-element imaging library, from ring-conforming meshes and sparse mesh operators to the forward and inverse solvers, plus validation. |
| <img src="_figures/nav_experimental.png" width="380"> | <ul><li>[**pvi-s4l**](pvi-s4l/): in silico study with a digital twin of the finger (automated simulations, isopotential lines, 3D sensitivity maps).</li><li>[**pvi-dsp**](pvi-dsp/): human study and the signal processing pipeline that prepares its data (alignment, reconstruction, segmentation, quality assessment).</li></ul> |
| <img src="_figures/nav_ml.png" width="380"> | [**pvi-ml**](pvi-ml/): blood pressure estimation (leakage-free partitioning, cache-aware sampling, training at scale, statistics). |

## How the pieces connect

```mermaid
flowchart LR
    RING[pvi-ring-prototype<br/>ring + electrodes]
    IMG[pvi-imaging<br/>meshes + solver]
    S4L[pvi-s4l<br/>digital twin]
    DSP[pvi-dsp<br/>human study + pipeline]
    ML[pvi-ml<br/>BP estimation]
    RING -->|ring geometry| IMG
    RING -->|electrode layout| S4L
    RING -->|hardware| DSP
    S4L -->|synthetic data with known truth| IMG
    IMG -->|solver + rasterizer| DSP
    DSP -->|beat-aligned HDF5 tensors| ML
```

## Problems I solved along the way

Most of these came from volume: 19 ring sizes, thousands of simulations and screenshots, 96 subjects and 1,960 models. At that scale, doing things by hand stops being an option.

| Problem | What I built | |
|---|---|---|
| Every ring size needs its own mesh, conforming to the ring and its electrode pads | A mesh generator driven by the ring's CAD parameters. Every operator the solver needs is built from sparse incidence matrices and computed once per mesh | [→](pvi-imaging/#meshing) |
| CNNs need pixel grids, but the solver outputs triangles | Exact, area-weighted rasterization stored as one sparse matrix, so converting thousands of frames is a single matrix product | [→](pvi-imaging/#rasterization) |
| Sim4Life is GUI-driven, but the synthetic dataset needed thousands of simulations | A scripted scheduler (build → voxelize → solve → log) whose output file names encode the parameters for post-processing | [→](pvi-s4l/#automating-sim4life) |
| Isopotential lines render too thin to survive a screenshot | Iso-surfaces instead of lines, a magenta frame as a crop marker, line extraction and thickening, then montages | [→](pvi-s4l/#isopotential-lines-from-screenshots) |
| Where in the finger does the measured impedance come from? | Per-tissue impedance attribution and 3D renderings of the region that carries 95 % of the signal | [→](pvi-s4l/#where-the-signal-comes-from) |
| The ring and the BP monitor share no clock, and the BP cuff recalibrates mid-recording | Alignment through ECG beat intervals, a pulse-arrival-time correction and a review step | [→](pvi-dsp/#stage-02-alignment) |
| Cuff recalibration and motion corrupt beats unpredictably | Rule-based BP checks plus outlier rejection on a signal that doesn't depend on the reconstruction; stored as masks of consecutive clean beats | [→](pvi-dsp/#stage-04-quality-assessment) |
| Overlapping input windows leak between the train and test sets | A bipartite-graph partition that removes the fewest samples while keeping the split ratio | [→](pvi-ml/#leakage-free-partition) |
| 400 GB spread over 91 HDF5 files; random minibatches thrash the disk | A lazy dataset with an LRU cache and a two-level stratified shuffle | [→](pvi-ml/#cache-aware-minibatch-sampling) |
| Jobs on a shared cluster get preempted | Checkpoints that restore weights, optimizer, scheduler, history and the data partition | [→](pvi-ml/#training-at-scale) |
| 80 multi-panel result figures must be comparable at a glance | Plotting rules that remove clutter without hiding data | [→](pvi-ml/#figures-at-scale) |
| Small per-subject samples and skewed errors | Permutation tests, percentile-based limits of agreement, a Wilson-bound quality index and a Wasserstein label gap | [→](pvi-ml/#statistics) |

## Publications

- G.-B. Ha et al. *A wearable electrical hemodynamic imaging ring.* arXiv:2604.14494, 2026. Under review at *Nature Communications*. [doi:10.48550/arXiv.2604.14494](https://doi.org/10.48550/arXiv.2604.14494)
- G.-B. Ha et al. *SRL-EII: a modular and efficient numerical solver for electrical impedance imaging.* IEEE ISBI 2025. [doi:10.1109/ISBI60581.2025.10981051](https://doi.org/10.1109/ISBI60581.2025.10981051)
- G.-B. Ha et al. *A wearable smart ring for measuring bioimpedance in the palmar digital arteries.* IEEE BSN 2024. [doi:10.1109/BSN63547.2024.10780710](https://doi.org/10.1109/BSN63547.2024.10780710)
- G.-B. Ha et al. *Peripheral vascular impedance imaging of palmar digital arteries.* EIT 2023. [zenodo.org/records/8037618](https://zenodo.org/records/8037618)
- G.-B. Ha. *A wearable smart ring for hemodynamic imaging and blood pressure monitoring.* PhD dissertation, University of Utah, 2026. [Link](https://doi.org/10.13140/RG.2.2.22089.79207)

## Acknowledgments

Thanks to my advisor, Benjamin Sanchez Terrones, and to:

- Fernando Guevara Vasquez and Huanan Zhang, for consultation on the inverse solver and on electrochemistry.
- Alexandra Boyadzhiev, for electrode deposition and characterization.
- Henry Crandall, for synthetic conductivity waveforms, help with the human study and an object-oriented refactor of the Sim4Life scripts.
- Dinali Assylbek, for the Sciospec interface and the Python port of the solver.
- Zhuyun Xie, for the Python port of the meshing tools.
- Lucas Takanori Sanchez Shiromizu, who co-maintained the ML pipeline and trained models.
