# Explainable and Uncertainty-Aware QSPR Modeling for Aqueous Solubility & Green Solvent Screening

## Overview
This project builds a reproducible **Quantitative Structure–Property Relationship (QSPR)** workflow to predict aqueous solubility ($\log S$, in $\text{mol/L}$) from molecular structures (**SMILES**), quantify prediction uncertainty across an ensemble of decision trees, interpret key chemical drivers using **SHAP**, and screen candidate **green solvents** alongside conventional reference solvents.

**Research Context:** Developed as a computational foundation for sustainable pharmaceutical process selection and green solvent evaluation using free, open-source tools (**Python**, **RDKit**, **Scikit-learn**, **SHAP**, **Google Colab**, and **GitHub**).

---

## Dataset & Molecular Descriptors
- **Dataset:** Delaney (ESOL) aqueous solubility dataset (1,128 molecules).
- **Train / Test Split:** 80% training set / 20% unseen holdout test set (`random_state=42`).
- **RDKit Molecular Descriptors (5 features):**
  - `MolWt`: Molecular weight
  - `MolLogP`: Wildman–Crippen octanol/water partition coefficient (lipophilicity)
  - `TPSA`: Topological polar surface area
  - `NumHDonors`: Hydrogen-bond donor count
  - `NumHAcceptors`: Hydrogen-bond acceptor count

---

## Model Performance & Uncertainty Quantification
A **Random Forest Regressor** (`200` trees) was trained on the five descriptors:
- **Test $R^2$:** `0.90`
- **Test RMSE:** `0.67` $\log(\text{mol/L})$

To support risk-aware screening rather than relying on point estimates alone, prediction uncertainty ($\pm 1\ \sigma$) was estimated from the **standard deviation of predictions across all 200 trees** in the ensemble, flagging higher-spread cases for closer verification.

| Parity Plot (Holdout Test Set) | Ensemble Uncertainty View |
| :---: | :---: |
| ![Parity Plot](figures/parity_plot.png) | ![Uncertainty Plot](figures/uncertainty_plot.png) |

---

## Model Explainability (SHAP)
Tree SHAP (`shap.TreeExplainer`) was used to inspect how each chemical descriptor pushes predicted solubility higher or lower across test molecules, linking data-driven predictions back to physical organic chemistry principles such as lipophilicity (`MolLogP`) and polarity (`TPSA`).

![SHAP Summary Plot](figures/shap_summary.png)

---

## Candidate Green & Conventional Solvent Screening
The trained model and uncertainty check were applied to candidate solvents—including bio-based/green solvents (such as **Ethanol**, **Ethyl Lactate**, **Gamma-Valerolactone (GVL)**, **Cyrene**, **2-MeTHF**, **Dimethyl Carbonate**, and **Glycerol**) and conventional solvents (**Acetone**, **Toluene**, **Hexane**)—to compare predicted $\log S$ and tree spread.

![Solvent Screening Plot](figures/solvent_screening_plot.png)

*Note: Predicted aqueous solubility and ensemble uncertainty are screening indicators and should be evaluated alongside experimental data, toxicity/safety profiles, boiling point, and reaction compatibility in real solvent selection.*

---

## How to Run (Free Tier)
1. Open the notebook (`Green_Solvent_QSPR_Prediction.ipynb`) in **Google Colab** (standard CPU runtime is sufficient; no paid tier or GPU required).
2. Run all cells sequentially from top to bottom (**Runtime -> Run all**).
3. Install `rdkit` and `shap` in Colab as included in the notebook cells.

---

## Repository Structure
- `Green_Solvent_QSPR_Prediction.ipynb` — End-to-end Colab notebook (data loading, RDKit descriptors, Random Forest training, uncertainty, SHAP, and solvent screening)
- `figures/` — Saved high-resolution plots (`parity_plot.png`, `uncertainty_plot.png`, `shap_summary.png`, `solvent_screening_plot.png`)
- `README.md` — Project documentation and summary of results# green-solvent-qspr-ml
Explainable and uncertainty-aware QSPR machine learning for aqueous solubility and green solvent screening using RDKit, Random Forest, and SHAP.
