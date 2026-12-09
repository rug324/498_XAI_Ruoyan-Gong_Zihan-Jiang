# 1. Dataset and Prediction Task
We selected the UCI Student Dropout dataset and focused on predicting Dropout versus Graduate. We excluded Enrolled students because their final academic outcomes were not available.

# 2.Choose contrastive as explanation principle
We chose the contrastive(Lipton) because advisors need to know why a student is predicted to drop out rather than graduate.

# 3. Two Prediction Times
We planned to compare an Enrollment Model with a First Semester Model. We excluded second semester features to avoid future information leakage.

# 4. Explanation Methods
We selected SHAP, LIME, and counterfactual explanations to evaluate explanation faithfulness and consistency. We also planned to introduce an artificial shortcut feature to test whether explanations could identify misleading model dependencies.

# 5. Stakeholder Evidence
We chose academic advisors as our target users. We decided to use published practitioner sources instead of interviews, as allowed by the course requirements.

# 6. Random Forest Models
We trained two Random Forest models with 300 trees using the same data split. The First Semester Model performed better, so we used it for our main explanation experiments.

# 7. Faithfulness Testing
We first tested SHAP faithfulness using a smaller Random Forest with 150 trees. We later repeated the experiment on the main 300 tree model to make the results consistent with our other experiments.

# 8. SHAP and LIME Comparison
We compared SHAP and LIME explanations for 60 students and found an average Top 3 overlap of 66.67%. We also examined LIME's local fit because the two methods sometimes produced different explanations.

# 9. Failed Explanation Analysis
We selected Student 756 because SHAP and LIME had no shared Top 3 features. We repeated LIME using ten random seeds and found that its local fit remained poor.

# 10. Counterfactual Constraints
We restricted counterfactual changes to approved courses and first semester grades to focus on academic performance. We later added a grade constraint because some initial results contained unrealistic academic combinations.

# 11. Shortcut Feature Experiment
We introduced an artificial feature strongly related to the training labels but unrelated to educational meaning. Both SHAP and LIME successfully identified this feature as an important model dependency.

# 12. Cross Time Explanation Comparison
We added a SHAP comparison between the Enrollment and First Semester Models to address our original research question. The mean Top 3 feature overlap was 36.11%, showing that explanations changed across prediction times.

# 13. Report Content Selection
Due to the eight page limit, we focused on the main faithfulness, explanation disagreement, counterfactual, and shortcut experiments. We kept the cross time explanation comparison in the Notebook but did not present its detailed results in the report.

# 14. Faithfulness and Usefulness
We decided to distinguish explanations that accurately reflect model behavior from explanations that are useful for academic advisors. Our counterfactual results showed that some valid changes were too large to be practical.

# 15. Feature Correlation Analysis
Our proposal suggested that correlated features might contribute to explanation disagreements. We did not directly test this relationship and instead examined the association between SHAP and LIME agreement and LIME's local fit.

# 16. Three Method Comparison
We compared SHAP and LIME systematically, but we did not perform the same comparison with counterfactual explanations for every student. The counterfactual search was restricted to two academic features, which limited direct comparison.

# 17. Additional Validation
We tested SHAP perturbation faithfulness on the First Semester Model but not the Enrollment Model. We also did not complete repeated cross validation, external dataset testing, or direct evaluation with academic advisors.
