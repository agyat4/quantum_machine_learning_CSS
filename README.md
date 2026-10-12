# Quantum Machine Learning for Conflict Fatality and Romantic Relationship Prediction: Entangled with Promise, Measured in Practice

[![Springer](https://img.shields.io/badge/Springer-SBP--BRiMS_2026-005A9C.svg)](https://link.springer.com/chapter/10.1007/978-3-032-40581-4_11)

Official implementation of the paper published in *Social, Cultural, and Behavioral Modeling (SBP-BRiMS 2026)*, Lecture Notes in Computer Science, vol. 16997. Read the paper on [SpringerLink](https://link.springer.com/chapter/10.1007/978-3-032-40581-4_11).

## Abstract
Quantum machine learning offers representational properties with theoretical alignment to prediction tasks prominent in the social and behavioral sciences. However, near-term quantum architectures have been evaluated predominantly on data geometries that may not reflect the ordinal measurement scales, structural sparsity, and distributional asymmetries commonly found in human behavioral and socio-political data, leaving this alignment largely unexplored in practice. This paper proposes an end-to-end quantum machine learning pipeline for social and behavioral classification tasks and evaluates four quantum classifiers against classical baselines on two established social science datasets, one drawn from psychometric survey instruments measuring relationship quality and the other from spatio-temporal records of armed conflict fatalities, under identical experimental constraints. By interrogating the resulting performance patterns, this study surfaces practical limitations, including the need for domain-specific encodings that preserve ordinal structure and imbalance-aware optimization that surfaces minority-class signal. This analysis further charts the engineering directions whose resolution would position quantum classifiers as genuinely competitive tools for modeling human behavioral dynamics in the social and behavioral sciences.

## Installation

```bash
git clone https://github.com/agyat4/quantum_machine_learning_CSS.git
cd quantum_machine_learning_CSS
pip install qiskit qiskit-machine-learning qiskit-aer
pip install pyarrow scikit-learn pandas numpy scipy matplotlib seaborn tqdm psutil joblib pylatexenc
```

> **Note**: All circuits run in noiseless statevector simulation; no quantum hardware or GPU is required. When run in Google Colab, the first notebook cell installs these packages automatically.

## Usage

### Data

Download the datasets from their original sources:

* **Conflict Fatality:** country-month features file `cm_features.parquet` from the [VIEWS 2023/24 prediction challenge](https://viewsforecasting.org/research/prediction-challenge-2023/).
* **Relationship Satisfaction:** Romantic Love Survey 2022 (Bode & Kavanagh), [doi:10.15139/S3/WBVMFG](https://doi.org/10.15139/S3/WBVMFG).

### Set the data path

Place the downloaded files in one folder, then point the notebook to it:

* **Local (Jupyter):** set the environment variable `CONFLICT_QML_BASE` to that folder, or edit the default `BASE` path in the first cell.
* **Google Colab:** place the files in `MyDrive/conflict_qml_imblance/`; the first cell mounts Google Drive.

> **Note**: Make sure every `BASE` path in the notebook points to your data folder. The QSVM & Pegasos cell (Phase 3) sets its own `BASE` path, so edit it there as well.

### Run

Open `conflict_qml_twophase_imblance.ipynb` and run all cells in order. Each phase writes its results as CSV files to the data folder. The results reported in the paper are provided in `Results/`.
