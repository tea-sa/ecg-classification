# ECG Classification with Calibrated, Explainable Deep Learning

Work in progress. Classifying 12-lead ECGs from PTB-XL into diagnostic superclasses, with patient-safe splits, calibration, and explainability.

**This is a research and learning project, not a diagnostic tool.**

## Data

PTB-XL v1.0.3, licensed under CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/). Preprocessed by the author (100 Hz version, labels aggregated into 5 diagnostic superclasses). This project is not endorsed by the dataset authors or PhysioNet.

- 21,799 ECGs in the dataset; 411 with no diagnostic superclass were excluded, leaving 21,388.
- Multi-label targets: NORM, MI, STTC, CD, HYP.
- Patient-safe split using the dataset's folds: train = folds 1-8 (17,084), validation = fold 9 (2,146), test = fold 10 (2,158). The test fold has not been used yet.

## Baseline results (validation set, fold 9)

Features: mean, standard deviation, min and max of each of the 12 leads (48 features). Model: logistic regression, one per class, with class weighting.

| Class | AUROC | F1 at 0.5 cutoff | Tuned cutoff | F1 at tuned cutoff |
|---|---|---|---|---|
| NORM | 0.775 | 0.701 | 0.48 | 0.704 |
| MI | 0.762 | 0.549 | 0.53 | 0.551 |
| STTC | 0.710 | 0.494 | 0.49 | 0.504 |
| CD | 0.815 | 0.598 | 0.63 | 0.613 |
| HYP | 0.850 | 0.497 | 0.62 | 0.537 |
| **Macro** | **0.783** | | | |

Observations:
- Class weighting left macro AUROC nearly unchanged (0.783 vs 0.778 without it) but raised F1 substantially for the minority classes (for example MI 0.283 to 0.549 and STTC 0.191 to 0.494).
- Per-class threshold tuning gave small F1 gains (largest for HYP, +0.04), suggesting the baseline is limited by its features rather than its decision threshold.

## Limitations

- The tuned cutoffs were chosen on the same validation data they are scored on, so the tuned F1 values are slightly optimistic. They will be frozen and applied once to the test fold.
- The data is from 1989-1996 on one manufacturer's devices, so it may not generalise to modern hospitals.
- Labels come from cardiologist and device reports, so some label noise is expected.
- Not clinically validated, and it should never be used for diagnosis.

## References

1. Wagner, P., Strodthoff, N., Bousseljot, R., Samek, W., & Schaeffter, T. (2022). PTB-XL, a large publicly available electrocardiography dataset (version 1.0.3). PhysioNet. RRID:SCR_007345. https://doi.org/10.13026/kfzx-aw45

2. Wagner, P., Strodthoff, N., Bousseljot, R.-D., Kreiseler, D., Lunze, F.I., Samek, W., Schaeffter, T. (2020). PTB-XL: A Large Publicly Available ECG Dataset. Scientific Data. https://doi.org/10.1038/s41597-020-0495-6

3. Pollard, T., Moody, B. E., Lehman, L., Gow, B., Fernandes, C., Xie, C., Johnson, A., Mark, R. G., & Heldt, T. (2026). PhysioNet as a global platform for biomedical research. Nature Health. https://doi.org/10.1038/s44360-026-00096-z
