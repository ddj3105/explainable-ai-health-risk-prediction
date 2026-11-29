
# Explainable AI Framework for Health Risk Prediction

## Project Overview

This project focuses on developing an Explainable Artificial Intelligence (XAI) framework for healthcare risk prediction using Machine Learning algorithms and explainability techniques.

The framework combines predictive models with SHAP, LIME, and Counterfactual Explanations to improve the interpretability and transparency of AI-based healthcare predictions.

## Objectives

- Develop machine learning models for heart disease risk prediction.
- Compare Logistic Regression, Random Forest, and XGBoost.
- Apply SHAP for global and local model interpretation.
- Use LIME to explain individual predictions.
- Explore counterfactual explanations to understand changes in model predictions.
- Evaluate predictive performance using standard classification metrics.

## Dataset

**Dataset:** BRFSS 2025 Dataset

- Records used: 297
- Clinical attributes: 14
- Problem type: Binary Classification
- Target:
  - 0: No Heart Disease
  - 1: Heart Disease Present

## Technologies Used

- Python
- NumPy
- Pandas
- Scikit-learn
- XGBoost
- SHAP
- LIME
- DiCE
- Matplotlib
- Seaborn
- Google Colab

## Machine Learning Models

1. Logistic Regression
2. Random Forest
3. XGBoost

## Explainable AI Techniques

**SHAP:** Explains feature contributions to model predictions.

**LIME:** Provides local explanations for individual predictions.

**Counterfactual Explanations:** Explores how changes in input features may change a model prediction.

## Reported Model Performance

| Metric | Result |
|---|---:|
| Accuracy | 85% |
| Precision | 88% |
| Recall | 78.57% |
| F1-score | 83.02% |
| ROC-AUC | 92.08% |

*These are reported project results. Refer to the actual evaluation notebook for model-specific results and reproducibility.*

## Project Structure

```text
explainable-ai-health-risk-prediction/
│
├── README.md
├── LICENSE
├── .gitignore
├── notebooks/
├── src/
├── data/
├── results/
└── images/
```

## Applications

- Healthcare risk prediction research
- Explainable Machine Learning
- AI model transparency
- Decision-support research

## Disclaimer

This project is intended for academic and research purposes only. It is not a clinically validated diagnostic system and should not be used for medical decision-making.

## Author

**Digambar Dhananjay Jadhav**

M.Tech – Computer Science and Engineering

GitHub: https://github.com/ddj3105

LinkedIn: https://www.linkedin.com/in/digambar-jadhav-2085b23a2
