# Installation and Execution Guide

## Agentic Hybrid Explainable AI Framework for Healthcare Prediction

This project implements a hybrid Explainable Artificial Intelligence (XAI) framework using the CDC Behavioral Risk Factor Surveillance System (BRFSS) 2025 dataset.

The implementation is developed for Google Colab with Google Drive integration.

## 1. System Requirements

- Google account
- Google Colab
- Google Drive
- Internet connection
- BRFSS 2025 SAS XPORT dataset (`LLCP2025.XPT`)

## 2. Dataset Preparation

The notebook expects the following Google Drive directory structure:

```text
MyDrive/
└── MTech_XAI_BRFSS_2025_XAI_RESEARCH_AI_AGENT/
    ├── Dataset/
    │   └── LLCP2025.XPT
    ├── Cache/
    ├── Models/
    ├── Results/
    ├── Figures/
    ├── Agent_Logs/
    ├── Experiments/
    └── Streamlit_App/
```

Obtain the BRFSS 2025 dataset from the CDC source and place the SAS XPORT file in the `Dataset` directory.

**Expected dataset filename:**

`LLCP2025.XPT`

The notebook uses `_MICHD` as its target variable.

## 3. Open the Google Colab Notebook

Open the project notebook:

`Agentic_Hybrid_XAI_Framework.ipynb`

Upload it to Google Colab or open it from your Google Drive.

## 4. Mount Google Drive

The first notebook cell mounts Google Drive:

```python
from google.colab import drive

drive.mount("/content/drive")
```

Authorize access to your Google Drive when prompted.

## 5. Configure the Project Directory

The notebook uses this project root:

```python
PROJECT_ROOT = (
    "/content/drive/MyDrive/"
    "MTech_XAI_BRFSS_2025_XAI_RESEARCH_AI_AGENT"
)
```

The notebook automatically creates the required output directories.

## 6. Install Dependencies

The notebook installs the following packages in its dependency installation cell:

```bash
pip install pandas numpy scipy scikit-learn \
xgboost shap lime langgraph langchain-core \
matplotlib seaborn pyreadstat joblib \
statsmodels streamlit
```

Alternatively, the dependencies are listed in:

`requirements.txt`

## 7. Execute the Notebook

Execute the notebook cells sequentially, starting from Cell 1.

The implementation covers:

1. Google Drive configuration and dataset verification.
2. BRFSS data loading and preprocessing.
3. Binary target creation and leakage control.
4. Feature preparation and missing-value handling.
5. Logistic Regression, Random Forest and XGBoost.
6. Predictive performance evaluation.
7. SHAP explanation generation and stability analysis.
8. LIME explanation generation and stability analysis.
9. Hybrid SHAP-LIME explanation fusion.
10. Explanation fidelity and robustness validation.
11. Five-agent LangGraph workflow.
12. Correlation-aware feature grouping.
13. Grouped permutation stability analysis.
14. Integrated research findings and consistency audits.

## 8. Experimental Results

The notebook saves experimental outputs under:

`Results/`

Additional directories include:

- `Models/` – model-related outputs
- `Cache/` – cached experimental data
- `Figures/` – generated visualizations
- `Agent_Logs/` – agent workflow logs
- `Experiments/` – experimental outputs
- `Streamlit_App/` – application-related directory

The consolidated research results are available in the GitHub repository:

[View Experimental Results](../results/README.md)

## 9. Reproducibility Notes

- Use the BRFSS 2025 dataset expected by the notebook.
- Maintain the specified Google Drive directory structure.
- Execute the notebook cells in their intended sequence.
- Ensure all dependencies install successfully.
- Review generated outputs and validation warnings.
- The committed experimental results are provided for reference.

## 10. Research Disclaimer

This framework is an academic research implementation. It is not a clinically validated diagnostic system and should not be used as a substitute for professional medical advice.

## Author

**Digambar Dhananjay Jadhav**

GitHub: https://github.com/ddj3105

LinkedIn: https://www.linkedin.com/in/digambar-jadhav-2085b23a2/
