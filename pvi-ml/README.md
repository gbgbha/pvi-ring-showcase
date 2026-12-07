[Overview](../) · [Ring](../pvi-ring-prototype/) · [Imaging](../pvi-imaging/) · [Digital twin](../pvi-s4l/) · [DSP & human study](../pvi-dsp/) · **Machine learning**

# pvi-ml: blood pressure from impedance images

![Roadmap of the machine learning study](_figures/roadmap.png)

| | |
|---|---|
| **Input** | 5 consecutive beats of either 40 × 40 conductivity images ([rasterized](../pvi-imaging/#rasterization) reconstructions) or 32-channel complex bioimpedance, each with the first and second time derivatives of its low-pass part ([pvi-dsp](../pvi-dsp/#stage-03-reconstruction-and-segmentation)) |
| **Output** | The full BP waveform (50 points) or systolic/diastolic only |
| **Model classes** | Linear regression (LR), MLP, CNN, CNN + BiLSTM + Transformer (CRT), CNN + BiLSTM + Samba (CRS) |
| **Configurations** | 5 classes × 2 inputs × 2 outputs = 20 |
| **Training schemes** | Subject-specific (× 91 subjects), population-within, population-disjoint, longitudinal recalibration |
| **Models trained** | 1,960 |
| **Data** | 91 subjects for development plus 5 held out; ≈ 400 GB of HDF5 |

*PyTorch for the models and MATLAB for evaluation figures. The code is not included.*

## Data pipeline

**Problem:** 400 GB does not fit in memory. Training also has to mix single-subject, multi-subject and load-on-demand datasets behind one interface.

**Approach:** a layered dataset hierarchy. Every layer above the raw reader shares one interface, defined by input mode, output mode and sequence length, so the trainer never needs to know where the samples came from.

```mermaid
flowchart LR
    INV[DatasetInventory<br/>find and filter .h5 files] --> RAW[RawDataset<br/>slice tensors from one file]
    RAW --> SGL[SingleDataset<br/>shape samples for the chosen<br/>input and output mode]
    SGL --> CMP[CompositeDataset<br/>stack subjects in memory]
    INV --> LZY[LazyDataset<br/>keeps only an index;<br/>loads on demand with an LRU cache]
    LZY -. reads through .-> RAW
```

Each file is one subject and session from [pvi-dsp](../pvi-dsp/#output). Its quality masks define which windows of 5 clean beats are valid samples.

## Leakage-free partition

**Problem:** each sample is a sliding window of 5 consecutive beats, so neighboring samples share up to 4 beats. Splitting at random puts the same beats in both train and test. The two obvious fixes both fail:

- Deleting every conflicting sample can wreck the 9 : 1 split ratio, or even empty the test set.
- Cutting the recording into contiguous train and test blocks avoids overlap but biases the split in time.

**Approach:** model the overlaps as a bipartite graph between train and test samples. Then repeatedly remove the most-connected sample from whichever side is above its quota.

![Bipartite graph partition](_figures/gbp.png)

```text
U, V ← random_split(samples, ratio = 9)            # provisional train / test
while overlaps(U, V) ≠ ∅:
    side ← U if |U| / |V| ≥ 9 else V                # trim the side that is over quota
    remove argmax_{s ∈ side} degree(s)              # the sample with the most overlaps
return U, V
```

At population scale (up to ~200k windows), overlaps only occur within a subject. The overlap matrix is therefore block-diagonal, and the cost drops from (Σ mᵢ)(Σ nᵢ) to Σ mᵢnᵢ.

The same idea extends to three partition schemes:

![Subject-specific, population-within and population-disjoint partitions](_figures/partition_schemes.png)

## Cache-aware minibatch sampling

**Problem:** the population datasets come from 91 files. A global shuffle touches a different file for almost every sample, so loading dominates training time. Reading the files in order is fast, but then every minibatch contains a single subject.

**Approach:** a two-level shuffle that never needs more than *G* files in memory:

```text
every epoch:
    files ← shuffle(source files)                    # level 1: order of subjects
    for group in chunks(files, G):                   # G files fit in the cache
        pool ← shuffle(all samples in group)         # level 2: mix subjects within the group
        yield minibatches of size B from pool
```

*G* = 1 gives sequential reading and *G* = all gives a global shuffle. I used *B* = *G* = 32, so each file is loaded once per epoch and each minibatch mixes up to 32 subjects.

![Sampling strategies](_figures/minibatch.png)

## Models

![Model architectures](_figures/models_architecture.png)

| Class | Parameters | Idea |
|---|---|---|
| LR | 96 K – 60 M | Baseline: a single linear layer on the flattened input |
| MLP | 4.8 M – 120 M | 5 hidden layers of 100 units |
| CNN | 100 M – 154 M | Spatiotemporal convolutions, then an MLP |
| CRT | 7.2 M – 7.5 M | Convolutional encoder → recurrent positional encoder (BiLSTM) → Transformer |
| CRS | 0.3 M – 2.2 M | Same front end → Samba blocks (Mamba + sliding-window attention) |

The loss combines point-wise error with waveform shape (cosine distance), with α = 0.2:

```math
\mathcal{L} = \alpha\,\lVert \mathbf{Y}-\hat{\mathbf{Y}}\rVert^2 + (1-\alpha)\left(1-\frac{\langle \mathbf{Y},\hat{\mathbf{Y}}\rangle}{\lVert\mathbf{Y}\rVert\,\lVert\hat{\mathbf{Y}}\rVert}\right)
```

## Training at scale

```mermaid
flowchart TD
    W[TrainingWorkflow] --> T[ModelTrainer<br/>one epoch of train + eval]
    W --> S[EarlyStopCounter<br/>arms only after accuracy ≥ 0.5]
    W --> M[MetricsTracker]
    W --> C[TrainingCheckpoint<br/>weights · optimizer · scheduler · history · partition]
    W --> P[ParamsLogger<br/>hyperparameters to JSON]
    C -. resume after preemption .-> W
```

- **Preemption.** The workflow saves a checkpoint every 50 epochs, every 3 hours and at every new best score. The checkpoint includes the train/test partition, so a resumed run never re-splits the data.
- **Convergence instead of fixed epochs.** The stopping counter only starts watching once accuracy (the mean Pearson r of SBP and DBP) reaches 0.5. Its patience is 200 epochs for subject-specific models and 50 for population models.
- **Batch-wise metrics.** MSE and MAE can be accumulated batch by batch, but Pearson r and cosine similarity cannot. Those are computed on the stacked predictions.
- **Compute.** The 1,820 subject-specific models trained on a lab workstation (Quadro RTX 6000). The population models were spread over the University of Utah's CHPC cluster and a 4 × H100 node at UIC.

<details>
<summary>Training curves, population-within models</summary>

![Training history](_figures/history_pw.png)

</details>

## Statistics

| Need | Method |
|---|---|
| Significance of correlations with ≤ 5,000 points | Studentized permutation test (50,000 permutations); t-distribution above that |
| Limits of agreement for skewed errors | 2.5th and 97.5th percentiles instead of mean ± 1.96 SD |
| Data quality that doesn't over-trust short recordings | Lower Wilson bound on the fraction of beats that passed [quality assessment](../pvi-dsp/#stage-04-quality-assessment) (below) |
| Distance between the train and test label distributions | Wasserstein-1 distance (fast approximation per epoch, exact at the end) |
| Subgroup differences (sex) | Mann–Whitney U test |

```math
\mathrm{DQI} = \frac{\hat p + \frac{z^2}{2N} - z\sqrt{\frac{\hat p(1-\hat p)}{N} + \frac{z^2}{4N^2}}}{1 + \frac{z^2}{N}}
```

Here p̂ is the fraction of clean beats, N the number of beats and z = 1.96.

The label gap explains a lot. For simple models, error grows with the gap between train and test labels. The holdout subjects sit 27 mm Hg away from the training distribution, against about 11 mm Hg for a typical within-population split.

![Model error versus data quality and label gap](_figures/model_robustness_label.png)

<details>
<summary>Error versus age, BMI and sex: no significant dependence</summary>

![Systolic error versus cohort characteristics](_figures/model_dependency_sbp.png)

</details>

## Figures at scale

**Problem:** the results take 80 four-panel figures (20 configurations × 4 evaluation sets), each with tens of thousands of points. They had to read cleanly at a glance and be comparable across figures without distorting the statistics.

**Rules applied to every figure:**

1. At most 3 ticks per axis, all whole numbers.
2. Axis limits cover at least 99 % of the points, padded as needed to satisfy rule 1.
3. Every histogram uses the same bin width, in every panel of every figure.
4. Absolute-error histograms stop at 100 mm Hg. Waveforms span 30–200 mm Hg, the same range as the quality-control rules.
5. Correlation plots and BP histograms share the same BP range.

![One of 80: PW17 (CRS, image input, waveform output)](_figures/results_pw17.png)

## Results

| Evaluation | Best SBP / DBP MAE (mm Hg) | Takeaway |
|---|---|---|
| Subject-specific | 4.7 / 3.4 (CRS) | Meets IEEE 1708 Grade A and BHS cumulative-error criteria |
| Population-within | 4.4 / 3.1 (CRT, CRS) | CRS matches CRT with a fraction of the parameters |
| Held-out subjects | 13.4 / 8.2 | Generalizing to new people is the open problem |
| Population-disjoint | 9.2 / 7.5 | Same conclusion when retrained without the test subjects |

<details>
<summary>Held-out subjects, PW17</summary>

![Holdout results](_figures/results_holdout17.png)

</details>

### Longitudinal recalibration

![Recalibration scheme](_figures/recalibration_scheme.png)

On day 5 without recalibration, waveform RMSE reaches 22.5 mm Hg. Recalibrating with the previous days' data brings it to 20.2 mm Hg, and same-day recalibration brings it to 6.6 mm Hg. The temporal models (CRT, CRS) drift far less than the feedforward ones.

## Folder layout

```
pvi-ml/
├── pipeline/    inventory, datasets (raw / single / composite / lazy), partitioner, batch sampler
├── models/      architectures, losses, metrics, trainer, workflow, checkpointing
├── scripts/     training and inference entry points (workstation and cluster)
├── analysis/    training reports
├── utils/       HDF5 I/O, shared constants
├── matlab/      result figures and statistics
├── _figures/
└── _videos/
```
