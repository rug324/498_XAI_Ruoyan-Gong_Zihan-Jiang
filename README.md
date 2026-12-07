# Student Dropout Explainability Analysis

This project studies student dropout prediction with explainable machine learning. It compares Random Forest models for enrollment-time data and first-semester data, then evaluates SHAP, LIME, counterfactual explanations, and an artificial shortcut feature.

## Dataset and Methods

The project uses the UCI Student Dropout and Academic Success dataset (UCI ID 697). The original data contains 4,424 students and 36 features. The target is converted to binary classification:

- `0`: Graduate
- `1`: Dropout

The Dropout and Graduate classes are used in this analysis. The notebook also:

- Uses an enrollment model and a first-semester model with shared train/test data.
- Applies median or mode imputation and one-hot encoding for categorical features.
- Uses Random Forest classifiers.
- Compares global and local explanations with SHAP and LIME.
- Tests explanation faithfulness, stability, counterfactuals, and shortcut feature dependence.

## Main Results

- The first-semester model performs better than the enrollment model. Dropout recall is 79.23% for the first-semester model and 57.04% for the enrollment model.
- SHAP and LIME share 66.67% of their top-three features on average.
- A faithfulness test shows that changing SHAP top-three features causes larger probability changes than changing bottom-three features: 0.0701 compared with 0.0004.
- A counterfactual search changes mainly passed-course counts and first-semester grades. It finds a successful counterfactual for 19 of 21 predicted dropout students.
- Both SHAP and LIME identify an artificial shortcut feature as a top-three feature for 100% of the 60 tested students. Flipping the shortcut changes the mean predicted dropout probability by 0.3517.
- SHAP explanations for enrollment and first-semester models share only 36.11% of top-three features on average.

## Run the Notebook

Open `Final_project_of_498.ipynb` in Jupyter Notebook or JupyterLab. The first code cell installs the required Python packages, including `ucimlrepo`, `pandas`, `numpy`, `matplotlib`, `scikit-learn`, `shap`, and `lime`.