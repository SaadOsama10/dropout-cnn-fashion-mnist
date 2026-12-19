<div align="center">

# 🧥 When Does Dropout Help a CNN?

**A controlled study of dropout rate and placement in a small CNN trained on Fashion-MNIST**

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/SaadOsama10/dropout-cnn-fashion-mnist/blob/main/Dropout_CNN_FashionMNIST.ipynb)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Keras](https://img.shields.io/badge/Keras-D00000?style=flat&logo=keras&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat&logo=tensorflow&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat&logo=pandas&logoColor=white)

</div>

## Overview

Dropout is often added by default to fight overfitting, but on a small network it can also cause **underfitting**. This project measures, under identical conditions, how two choices change accuracy and the generalization gap (train accuracy − test accuracy):

- **Experiment A, dropout rate:** 0 (baseline), 0.1, 0.3, 0.5, 0.7 after the Flatten layer
- **Experiment B, dropout placement** at a fixed rate of 0.3: `none`, `conv` (after each pooling layer), `dense` (after Flatten), `both`

Every setting was trained with **3 random seeds** (27 runs in total), and accuracy was re-evaluated with dropout switched off, so the numbers reflect the real model and not the noisy training-time accuracy.

## 🏗️ Setup

| | |
|---|---|
| Data | Fashion-MNIST: 50,000 train / 10,000 validation / 10,000 test (fixed split, seed 42) |
| Model | Conv(32) → MaxPool → Conv(64) → MaxPool → Flatten → Dense(100) → Softmax(10), **38,390 parameters** |
| Training | RMSprop (lr = 1e-4), batch size 128, 20 epochs, categorical cross-entropy |

## 📊 Results (mean ± std over 3 seeds, %)

**Experiment A: dropout rate** (placement `dense`)

| Rate | Train acc | Test acc | Gap |
|:---:|:---:|:---:|:---:|
| 0.0 (baseline) | 86.21 ± 0.11 | 85.37 ± 0.09 | 0.84 |
| **0.1** | 86.80 ± 0.13 | **85.72 ± 0.14** | 1.08 |
| 0.3 | 86.55 ± 0.15 | 85.64 ± 0.18 | 0.91 |
| 0.5 | 85.78 ± 0.33 | 85.03 ± 0.42 | 0.75 |
| 0.7 | 83.92 ± 0.60 | 83.19 ± 0.68 | 0.73 |

**Experiment B: dropout placement** (rate 0.3)

| Placement | Train acc | Test acc | Gap |
|:---:|:---:|:---:|:---:|
| none | 86.20 ± 0.15 | 85.42 ± 0.10 | 0.77 |
| conv | 85.05 ± 0.21 | 84.37 ± 0.20 | 0.68 |
| **dense** | 86.60 ± 0.23 | **85.67 ± 0.17** | 0.93 |
| both | 83.85 ± 0.81 | 83.03 ± 0.91 | 0.82 |

<p align="center">
  <img src="assets/expA_accuracy.png" width="45%" alt="Experiment A accuracy"/>
  <img src="assets/expB_accuracy.png" width="45%" alt="Experiment B accuracy"/>
</p>

## 💡 Key findings

1. **The baseline barely overfits.** Its gap is under 1 point, so there is little overfitting for dropout to fix.
2. **Light dropout after Flatten helps slightly.** A rate of 0.1–0.3 gives the best test accuracy (+0.3 points over the baseline).
3. **Heavy dropout underfits.** At 0.7, train and test accuracy *both* fall by about 2 points. The gap shrinks only because the model learns less.
4. **Placement matters more than rate.** Dropout on the convolutional layers (`conv`, `both`) cuts test accuracy by 1–2.4 points and makes runs less stable across seeds.

**Takeaway:** for a small CNN, use light dropout before the dense layer only, and judge it on test accuracy rather than the gap alone.

## 📁 Repository

```
├── Dropout_CNN_FashionMNIST.ipynb   # full pipeline: data → model → experiments → plots
├── results/
│   ├── experiment_A.csv             # 15 runs: rate × seed
│   └── experiment_B.csv             # 12 runs: placement × seed
└── assets/                          # figures used in this README
```

## 🚀 Run

Open the notebook in Colab with the badge above, or run it locally:

```bash
pip install tensorflow pandas matplotlib
jupyter notebook Dropout_CNN_FashionMNIST.ipynb
```

## 👥 Team

Deep Learning course project at Fatih Sultan Mehmet Vakıf University. Experiment A was run by Muhammad Waleed, Experiment B by Abdulrahman, and the analysis and plots by Zaryab, all on the shared pipeline in this notebook.

---

<sub>Deep Learning course · Fatih Sultan Mehmet Vakıf University · Fall 2026</sub>
