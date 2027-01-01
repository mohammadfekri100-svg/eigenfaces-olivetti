<div align="center">

# Eigenfaces & Fisherfaces on Olivetti Faces

**Mathematical Foundations and Experimental Analysis of Subspace Methods for Closed-Set and Open-Set Face Recognition**

[![Python](https://img.shields.io/badge/Python-3.13-3776AB?logo=python&logoColor=white)](#)
[![NumPy](https://img.shields.io/badge/NumPy-2.4.6-013243?logo=numpy&logoColor=white)](#)
[![SciPy](https://img.shields.io/badge/SciPy-1.16.3-8CAAE6?logo=scipy&logoColor=white)](#)
[![LaTeX](https://img.shields.io/badge/LaTeX-XeLaTeX%20%2B%20xepersian-008080?logo=latex&logoColor=white)](#)
[![Dataset](https://img.shields.io/badge/Dataset-Olivetti%20(400%20imgs)-FF6F00)](#)

</div>

---

## System & Evaluation Pipeline

~~~mermaid
flowchart LR
    A["Olivetti Faces<br/>400 imgs · 64×64 · 40 IDs"] --> B["Small-Matrix Trick<br/>L = AᵀA/(N-1) · O(dN²+N³)"]
    B --> C{"Nested 5-Fold CV<br/>(Inner 4-Fold)"}
    C --> D1["Standard PCA<br/>93.75% ± 1.98%"]
    C --> D2["Reg. Whitened PCA<br/>95.50% ± 1.90%"]
    C --> D3["Fisherfaces (PCA+LDA)<br/>99.25% ± 1.12%"]
    B --> E["3-State Open-Set<br/>DFFS (Non-Face) · DIFS (Unknown)"]
~~~

---

## Key Experimental Results

### 1. Nested 5-Fold Stratified CV (Reduced Selection Bias)
Nested CV (Outer 5-Fold, Inner 4-Fold) was used to reduce hyperparameter-selection bias; all preprocessing is fitted strictly inside each training fold ($d_{\mathrm{PCA}}=120 \le N-C$ pre-specified for Fisherfaces). Reported **Mean ± SD** reflects variability across the 5 outer folds (not a 95% confidence interval).

| Method | OOF Accuracy | Outer-Fold Mean ± SD |
| :--- | :---: | :---: |
| **Standard PCA (1-NN)** | 93.75% | 93.75% ± 1.98% |
| **Regularized Whitened PCA (1-NN)** | 95.50% | 95.50% ± 1.90% |
| **Fisherfaces (PCA + Reg. LDA, 1-NN)** | **99.25%** | **99.25% ± 1.12%** |

* **Paired Exact McNemar Tests (Holm-adjusted, supplementary):**
  * Fisherfaces vs. Standard PCA: $n_{10}=2,\; n_{01}=24,\; p_{\text{holm}} = 3.15 \times 10^{-5}$
  * Fisherfaces vs. Reg-Whitened PCA: $n_{10}=1,\; n_{01}=16,\; p_{\text{holm}} = 5.49 \times 10^{-4}$
  * Reg-Whitened vs. Standard PCA: $n_{10}=5,\; n_{01}=12,\; p_{\text{holm}} = 0.1435$ (not significant)
  * *Note:* Nominal $p$-values should be interpreted cautiously due to within-subject image correlation and overlapping CV training folds.

### 2. Runtime & Peak Python-Traced Memory Benchmark
Benchmarked on $A \in \mathbb{R}^{4096 \times 280}$ (7 runs post warm-up; Python 3.13.18, NumPy 2.4.6, SciPy 1.16.3, Linux x86_64, 2 vCPUs). Memory is measured via `tracemalloc` (**Peak Python-Traced Memory**, which does not capture all native BLAS/C allocations).

| Method | Total Runtime (ms) | Peak Python-Traced Memory |
| :--- | :---: | :---: |
| **Small-Matrix Trick (Full Pipeline)** | **41.81 ms** (build 14.90 ± 16.21, solve+map 26.91 ± 8.43) | **9.39 MiB** |
| **Economy SVD** | 170.55 ± 17.35 ms | 18.10 MiB |
| **Full Covariance ($4096 \times 4096$)** | 23,162.53 ms (build 283.33, solve 22,879.20) | 320.03 MiB |

### 3. Open-Set Recognition & Robustness
* **3-State Open-Set (Val-calibrated, frozen for Test):** 32 known IDs (192 train, **64 Val genuine**, **64 Test genuine**) and 8 unseen IDs (**40 Val impostor**, **40 Test impostor**). Val EER = `17.34%` at DIFS threshold `5.303` → Test AUROC `0.9000`, Test FAR `12.50%`, Test FRR `25.00%`. DFFS (`>7.91`) rejected `100%` of evaluated synthetic uniform-noise samples (40 images; not general non-face detection).
* **Robustness (separate 70/30 split, clean acc `93.33%`, fixed $k=59$ median of Inner CV):**
  * *Additive Brightness Perturbations ($I+b$):* `93.33%` ($0.0$) → `15.00%` ($-0.15$) → `2.50%` ($+0.30$).
  * *Gaussian Noise (5 seeds, shared base pattern per seed):* `92.50% ± 0.59%` at $\sigma=0.15$.
  * *Resolution (anti-aliased downsampling + bilinear upsampling):* `93.33%` ($32\times32$), `89.17%` ($16\times16$).

---

## Visual Gallery

| Dataset & Variance | Eigenfaces & Reconstructions | Splits & Errors |
| :---: | :---: | :---: |
| ![](report/figures/sample_identities.png) | ![](report/figures/top_eigenfaces.png) | ![](report/figures/accuracy_vs_k_splits.png) |
| ![](report/figures/explained_variance.png) | ![](report/figures/reconstructions.png) | ![](report/figures/misclassifications.png) |

| Open-Set & Calibration | Model Comparisons | Robustness & Runtime |
| :---: | :---: | :---: |
| ![](report/figures/unknown_identity_distances.png) | ![](report/figures/fisherfaces_vs_eigenfaces.png) | ![](report/figures/robustness_analysis.png) |
| ![](report/figures/openset_far_frr_eer.png) | ![](report/figures/confusion_matrix.png) | ![](report/figures/runtime_benchmark.png) |

## Compile Report

~~~bash
cd report
xelatex -interaction=nonstopmode report_fa.tex
xelatex -interaction=nonstopmode report_fa.tex
~~~
