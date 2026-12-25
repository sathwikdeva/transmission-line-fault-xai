# Explainable AI-Based Transmission Line Fault Classification

**Presented at:** 7th IEEE Sustainable Power and Energy Conference (iSPEC 2026), Paper ID 766  
**Authors:** Devana Bala Sathwik, Porupureddy Rahul Sai Sri Praharsha, Muthukumari S, Rahul Satheesh

## Overview
A six-class transmission line fault classifier (**No Fault, LG, LL, LLG, LLL, LLLG**) built on a public Simulink dataset (7,861 instantaneous current and voltage samples). Beyond achieving high accuracy, this project audits whether the models learn real power-system physics or exploit a simulator artefact.

## Key Steps
- **Feature Engineering:** Added 6 features (`Izero`, `Imag`, `Iimb`, and voltage equivalents).
- **Imbalance Handling:** Applied **SMOTE-Tomek** strictly on training folds (leakage-safe).
- **Models:** Random Forest and XGBoost (300 trees), plus baselines (LR, k-NN, SVM, MLP).
- **Validation:** 80/20 split, 3×5 repeated stratified CV, noise sweep (60–20 dB), ablation study, and an independent simulation.
- **Explainability:** Used **SHAP** to inspect feature attributions.

## Main Results
| Model | Raw Features | Engineered Features |
| :--- | :---: | :---: |
| Random Forest | 86.59% | **99.87%** |
| XGBoost | 80.86% | **99.81%** |

**Key Finding:** Most of the accuracy jump comes from separating balanced three-phase faults (**LLL vs. LLLG**) using a sub-ampere simulator offset (~0.7 A vs. 0.001 A). Under noise below 40 dB or a 1 A dead-band, that separation collapses—merging LLL and LLLG keeps accuracy at **≥99.6%**.

## Files
- `fault_classification_xai.ipynb` – Full training, evaluation, noise sweep, and SHAP notebook.
