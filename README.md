# A wearable smart ring for hemodynamic imaging and blood pressure monitoring

**Gia-Bao Ha** · PhD in Electrical and Computer Engineering, University of Utah, 2026 · Advisor: Benjamin Sanchez Terrones

The ring has 8 dry electrodes that measure 32 bioimpedance channels around the finger. A finite-element solver turns those measurements into conductivity images of the finger's cross-section, and deep networks estimate blood pressure from the image sequences.

> [!NOTE]
> The code lives in the lab's private repositories. This repo walks through the project with its figures, along with the engineering problems I solved along the way. The folders mirror the original repos, but their code is not included.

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

| | Folder | Inside |
|:---:|---|---|
| [<img src="_figures/nav_sensor.png" height="120">](pvi-hardware-design/) | [**pvi-hardware-design**](pvi-hardware-design/) | Ring housing and electrode design |
| [<img src="_figures/nav_imaging.png" height="120">](pvi/#imaging-library) | [**pvi**](pvi/#imaging-library) · imaging library | Meshing, forward and inverse solvers, validation |
| [<img src="_figures/nav_insilico.png" height="120">](pvi-s4l/) | [**pvi-s4l**](pvi-s4l/) · digital twin | Automated simulations, isopotential lines, 3D sensitivity maps |
| [<img src="_figures/nav_invivo.png" height="120">](pvi/#human-study) | [**pvi**](pvi/#human-study) · human study | Electrode tests, aligning two recording systems, signal quality, dataset export |
| [<img src="_figures/nav_ml.png" height="120">](pvi-ml/) | [**pvi-ml**](pvi-ml/) | Leakage-free partitioning, cache-aware sampling, training at scale, statistics |

## Problems I solved along the way

Most of these came from volume: thousands of simulations, thousands of screenshots, 96 subjects and 1,960 models. At that scale, doing things by hand stops being an option.

| Problem | What I built | |
|---|---|---|
| Sim4Life is GUI-driven, but the synthetic dataset needed thousands of simulations | A scripted scheduler (build → voxelize → solve → log) whose output file names encode the parameters for post-processing | [→](pvi-s4l/#automating-sim4life) |
| Isopotential lines render too thin to survive a screenshot | Iso-surfaces instead of lines, a magenta frame as a crop marker, line extraction and thickening, then montages | [→](pvi-s4l/#isopotential-lines-from-screenshots) |
| Where in the finger does the measured impedance come from? | Per-tissue impedance attribution and 3D renderings of the region that carries 95 % of the signal | [→](pvi-s4l/#where-the-signal-comes-from) |
| CNNs need pixel grids, but the solver outputs triangles | Rasterization of the mesh to 40 × 40 images by clipping each triangle against each pixel | [→](pvi/#imaging-library) |
| The ring and the BP monitor share no clock, and the BP cuff recalibrates mid-recording | Alignment through ECG beat intervals, a pulse-arrival-time correction and a review step | [→](pvi/#aligning-two-unsynchronized-systems) |
| Overlapping input windows leak between the train and test sets | A bipartite-graph partition that removes the fewest samples while keeping the split ratio | [→](pvi-ml/#leakage-free-partition) |
| 400 GB spread over 91 HDF5 files; random minibatches thrash the disk | A lazy dataset with an LRU cache and a two-level stratified shuffle | [→](pvi-ml/#cache-aware-minibatch-sampling) |
| Jobs on a shared cluster get preempted | Checkpoints that restore weights, optimizer, scheduler, history and the data partition | [→](pvi-ml/#training-at-scale) |
| 80 multi-panel result figures must be comparable at a glance | Plotting rules that remove clutter without hiding data | [→](pvi-ml/#figures-at-scale) |
| Small per-subject samples and skewed errors | Permutation tests, percentile-based limits of agreement, a Wilson-bound quality index and a Wasserstein label gap | [→](pvi-ml/#statistics) |

## Publications

- G.-B. Ha et al. *A wearable electrical hemodynamic imaging ring.* [arXiv:2604.14494](https://arxiv.org/abs/2604.14494), 2026 (under review).
- G.-B. Ha et al. *SRL-EII: a modular and efficient numerical solver for electrical impedance imaging.* ISBI 2025.
- G.-B. Ha et al. *A wearable smart ring for measuring bioimpedance in the palmar digital arteries.* BSN 2024.
- G.-B. Ha et al. *Peripheral vascular impedance imaging of palmar digital arteries.* EIT 2023.
- G.-B. Ha. *A wearable smart ring for hemodynamic imaging and blood pressure monitoring.* PhD dissertation, University of Utah, 2026. <!-- TODO: add link -->

## Acknowledgments

Thanks to my advisor, Benjamin Sanchez Terrones, and to:

- Fernando Guevara Vasquez and Huanan Zhang, for consultation on the inverse solver and on electrochemistry.
- Alexandra Boyadzhiev, for electrode deposition and characterization.
- Henry Crandall, for synthetic conductivity waveforms, help with the human study and an object-oriented refactor of the Sim4Life scripts.
- Dinali Assylbek, for the Sciospec interface and the Python port of the solver.
- Zhuyun Xie, for the Python port of the meshing tools.
- Lucas Takanori Sanchez Shiromizu, who co-maintained the ML pipeline and trained models.
