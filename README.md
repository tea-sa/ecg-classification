# ECG Classification with Calibrated, Explainable Deep Learning

Work in progress. Classifying 12-lead ECGs from PTB-XL into diagnostic superclasses, with patient-safe splits, calibration, and explainability.

**This is a research and learning project, not a diagnostic tool.**

## Data

PTB-XL v1.0.3, licensed under CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/). Preprocessed by the author (100 Hz version, labels aggregated into 5 diagnostic superclasses). This project is not endorsed by the dataset authors or PhysioNet.

## References

1. Wagner, P., Strodthoff, N., Bousseljot, R., Samek, W., & Schaeffter, T. (2022). PTB-XL, a large publicly available electrocardiography dataset (version 1.0.3). PhysioNet. RRID:SCR_007345. https://doi.org/10.13026/kfzx-aw45

2. Wagner, P., Strodthoff, N., Bousseljot, R.-D., Kreiseler, D., Lunze, F.I., Samek, W., Schaeffter, T. (2020). PTB-XL: A Large Publicly Available ECG Dataset. Scientific Data. https://doi.org/10.1038/s41597-020-0495-6

3. Pollard, T., Moody, B. E., Lehman, L., Gow, B., Fernandes, C., Xie, C., Johnson, A., Mark, R. G., & Heldt, T. (2026). PhysioNet as a global platform for biomedical research. Nature Health. https://doi.org/10.1038/s44360-026-00096-z


Class weighting left AUROC nearly unchanged (0.783 vs 0.778) but raised F1 substantially for minority classes.
