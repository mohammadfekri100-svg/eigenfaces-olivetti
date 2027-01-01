# Eigenfaces & Fisherfaces on Olivetti Faces

Leakage-free numerical linear algebra study of **Eigenfaces (PCA)**, **Regularized Whitened PCA**, and **Fisherfaces (PCA + Regularized LDA)** on the Olivetti Faces dataset.

## Nested 5-Fold Stratified CV Results
| Method | OOF Accuracy | Outer-Fold Mean ± Std |
| :--- | :---: | :---: |
| Standard PCA (1-NN) | 93.75% | 93.75% ± 1.98% |
| Regularized Whitened PCA (1-NN) | 95.50% | 95.50% ± 1.90% |
| **Fisherfaces (PCA + Reg. LDA)** | **99.25%** | **99.25% ± 1.12%** |

## Runtime & Peak Memory Benchmark ($A \in \mathbb{R}^{4096 \times 280}$)
- **Small-Matrix Trick (Full Pipeline):** `41.81 ms` | `9.39 MiB`
- **Economy SVD:** `170.55 ± 17.35 ms` | `18.10 MiB`
- **Full Covariance ($4096 \times 4096$):** `23,162.53 ms` | `320.03 MiB`
