# Testing Explanations of Student Dropout Predictions

DSCI 498 / ECE 350/450: Explainable AI, Final Project
Ruoyan Gong and Zihan Jiang

This project asks whether explanations of a student dropout model can be trusted by academic advisors. We train Random Forest models on enrollment-time and first-semester data, then test three explanation methods (TreeSHAP, LIME, and constrained counterfactuals) for faithfulness, agreement, and robustness, including a stress test with a planted shortcut feature.

## Repository contents

| File | Description |
|---|---|
| `Final_project_of_498.ipynb` | All code and stored outputs |
| `498_Final_Report.pdf` | Final report |
| `decision_log.md` | Decision log |
| `AI_use_reflection.pdf` | AI-use reflection |
| `README.md` | This file |

(Edit file names to match the repo.)

## Data

We use the UCI **Predict Students' Dropout and Academic Success** dataset (UCI ID 697, DOI 10.24432/C5MC89), which has 4,424 students and 36 features. We drop the `Enrolled` class and keep a binary target (3,630 students):

- `0`: Graduate
- `1`: Dropout

We split the data 80/20 into training and test sets (stratified, `random_state=42`). Two feature sets are used:

- **Enrollment model**: 18 features available at enrollment
- **First-semester model**: the same 18 plus 6 first-semester academic features

Second-semester features, tuition status, and macroeconomic indicators are excluded to reduce the risk of leakage.

## Main results

| Finding | Result |
|---|---|
| Model comparison (H1) | First-semester model: dropout recall 0.7923, ROC-AUC 0.9298. Enrollment model: 0.5704 and 0.7663. |
| SHAP faithfulness (pre-specified test, main model) | Perturbing SHAP Top-3 features changed dropout probability by 0.1028 on average, vs. 0.0014 for Bottom-3 (95% CI of difference [0.0907, 0.1120]; Top-3 larger for 60/60 students). |
| SHAP–LIME agreement (H2) | Mean Top-3 overlap 66.67%. Agreement rose with LIME local fit (Spearman ρ = 0.46, p < 0.001). |
| LIME stability, case 756 | Zero overlap with SHAP; local R² stayed between 0.045 and 0.068 across 10 seeds. |
| Counterfactuals | Search over approved courses and first-semester grade only. Found for 19 of 21 predicted-dropout students; 13 of 19 needed large changes. |
| Shortcut stress test (H3) | SHAP and LIME ranked the shortcut in the Top-3 for 60/60 students. Flipping it changed predicted probability by 0.3517 on average (mean absolute change). Shortcut model test ROC-AUC fell to 0.8394. |
| Supplementary (not in report) | SHAP Top-3 overlap between the enrollment and first-semester models: 36.11%. |

## Report to notebook map

| Report | Notebook section |
|---|---|
| §2, Table 1 | 1–2 (data), 4 (model comparison) |
| §3, Figure 1 (faithfulness test) | 5.1 |
| §4, Figures 2–3, Table 2 | 5 (SHAP), 6 (LIME), 7 (comparison and H2 test) |
| §4.1, Table 3 (case 756) | 7 (disagreement case), 8 (LIME stability) |
| §5, Table 4 (counterfactuals) | 9 |
| §6, Figure 4, Table 5 (shortcut) | 10 |
| §7.2 (abandoned pilot test) | 3 |

Section 3 of the notebook is an earlier pilot faithfulness test on a smaller Random Forest (150 trees, depth 8). It was superseded by Section 5.1 and is kept to document that decision.

## How to run

1. Open `Final_project_of_498.ipynb` in Google Colab, Jupyter Notebook, or JupyterLab.
2. Run all cells in order (in Colab, use **Runtime → Restart and run all**).

The first code cell installs `ucimlrepo`, `pandas`, `numpy`, `matplotlib`, `scikit-learn`, `shap`, and `lime`. An internet connection is needed to install them and to download the dataset with `ucimlrepo`. All random steps use fixed seeds (`RANDOM_STATE = 42`; LIME repeats use seeds 0–9), so a full run should reproduce the stored results.
