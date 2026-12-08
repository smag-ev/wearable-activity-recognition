# Wrist and Ankle Human Activity Recognition

Classifying daily activities from wrist and ankle inertial sensors (accelerometer, gyroscope, magnetometer; 18 channels) on the open **FORTH-TRACE** dataset. The repository has two parts:

1. **Baseline reproduction** of Gorjani et al. (2026), [doi:10.3389/fbioe.2026.1926076](https://doi.org/10.3389/fbioe.2026.1926076).
2. **Calibration-efficient extension** that tests how well the method works on a *new person* and how little calibration data it needs.

## Key results (extension, leave-one-participant-out, 15 participants, 3 seeds)

| Setting | 7-class acc. | 4-class acc. |
|---|---|---|
| Base (no calibration, K = 0) | 62.4% (ENS) | 93.6% (ENS) |
| SFS, K = 20 windows (under 1 min) | 64.2% (ENS) | 94.6% (ENS) |
| Full-recording standardisation (K = all) | 66.4% (ENS) | 95.2% (ENS) |

- **Noise robustness** (σ = 0.5× channel std): proposed ENS 40.8% and RF 46.6%, versus 19.7% for the baseline ANN.
- **Latency:** feature extraction plus ensemble takes about 8.9 ms per 2343.75 ms window.
- Random window splits overstate accuracy: features + SVM drops from 81.6% (random split) to 61.7% (LOPO).

Full tables are in [`results/extension/summary.txt`](results/extension/summary.txt).

![Calibration budget](results/extension/fig_calibration.png)
![Noise robustness](results/extension/fig_noise.png)

## Project structure

```
.
├── notebooks/
│   ├── 01_baseline_reproduction.ipynb   # six classifiers, raw vs. features, cross-group evaluation
│   └── 02_calibration_extension.ipynb   # LOPO, SFS, ensemble, ablations, robustness, latency
├── results/
│   ├── baseline/                        # tables and figures from notebook 01
│   └── extension/                       # tables, figures and summary.txt from notebook 02
├── docs/
│   ├── baseline_report.pdf              # write-up of the baseline reproduction
│   ├── extension_paper.pdf              # write-up of the extension
│   └── references/                      # base paper
├── data/                                # place the dataset here (see data/README.md)
├── requirements.txt
└── LICENSE
```

## Setup

```bash
git clone <https://github.com/smag-ev/wearable-activity-recognition>
cd <wearable-activity-recognition>
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

Download FORTH-TRACE from [Zenodo](https://zenodo.org/records/841301) and unzip it to `data/dataset/` so the `part0` ... `part14` folders are inside it. Details are in [`data/README.md`](data/README.md).

## Running

Start Jupyter from the `notebooks/` folder so the relative paths resolve:

```bash
cd notebooks
jupyter notebook
```

- `01_baseline_reproduction.ipynb`: run all cells. Outputs go to `results/baseline/`.
- `02_calibration_extension.ipynb`: run all cells. Set `QUICK = True` in the first code cell for a fast single-seed run; the full run takes about 20 to 60 minutes. Outputs go to `results/extension/`.

## Methods

### 1. Baseline reproduction
Compares six classifiers (SVM, logistic regression, ANN, decision tree, random forest, entropy tree) on raw 120-sample windows and on compact extracted features, within one participant group and across groups (train on D1, test on D2). It also includes a hidden-layer sweep, majority voting, predictor importance and an inference timing test. Four configurations are compared: paper-style raw baseline, window features, per-participant standardisation, and merged 4-class labels.

### 2. Extension
- **Strict evaluation:** leave-one-participant-out, several seeds, per-participant results and Wilcoxon tests.
- **Shrinkage few-shot standardisation (SFS):** a person is standardised with only K unlabelled windows, shrunk toward population statistics (K = 0 means no calibration).
- **Overlapping training windows:** 50% overlap for training, non-overlapping windows for testing.
- **Soft-voting ensemble:** logistic regression, ANN and random forest.
- **Robustness:** wrist-only, ankle-only and noisy-signal tests, plus inference timing.

Scores are the average of per-class accuracies on 7 classes and on 4 classes (talking variants merged).

## Authors

- Muhammad Aun
- Maaz Sher

Department of Artificial Intelligence, National University of Computer and Emerging Sciences (FAST-NUCES), Islamabad, Pakistan.

## References

- O. M. Gorjani, R. Jaros, P. Bilik, *Sensor-based human activity recognition using wrist and ankle wearables*, Frontiers in Bioengineering and Biotechnology, 14:1926076, 2026.
- K. Karagiannaki, A. Panousopoulou, P. Tsakalides, *A Benchmark Study on Feature Selection for Human Activity Recognition*, UbiComp 2016 (FORTH-TRACE dataset).

## License

MIT, see [`LICENSE`](LICENSE). The dataset and the base paper are subject to their own licenses.
