# Agentic Hybrid Explainable AI Framework for Healthcare Risk Prediction

An academic research implementation combining machine learning, SHAP, LIME, correlation-aware explainability, and a multi-agent workflow for healthcare risk prediction using the **CDC Behavioral Risk Factor Surveillance System (BRFSS) 2025** dataset.

## 1. Project Overview

Machine learning models can generate healthcare risk predictions, but understanding why a model produces a particular prediction is equally important.

This project investigates an Agentic Hybrid Explainable AI (XAI) framework that integrates:

- Predictive machine learning models.
- SHAP and LIME feature-attribution explanations.
- Explanation stability analysis.
- Correlation-aware explainability.
- Hybrid SHAP–LIME agreement and disagreement analysis.
- A five-agent workflow for prediction, explanation, validation, and reporting.

The objective is to examine the consistency, interpretability, and limitations of model explanations rather than to claim clinical reliability.

## 2. Research Objectives

1. Develop and evaluate stability-aware SHAP and LIME explanations for healthcare prediction models.
2. Investigate correlation-aware explainability techniques and hybrid explanation analysis to improve the interpretation of feature contributions.
3. Implement a multi-agent workflow to coordinate prediction, explanation generation, validation, and reporting.

## 3. Dataset

| Attribute | Description |
|---|---|
| Dataset | CDC Behavioral Risk Factor Surveillance System (BRFSS) 2025 |
| Source | Centers for Disease Control and Prevention |
| Domain | Public health and healthcare risk prediction |
| Data type | Structured health survey data |
| Application | Machine learning-based healthcare risk prediction |

**Dataset source:** https://www.cdc.gov/brfss/

Dataset preprocessing, feature selection, and experimental preparation are documented in the research notebook.

The raw dataset is not included in this repository. Refer to the official CDC source for dataset access.

## 4. Machine Learning Models

Three predictive models are evaluated:

- Logistic Regression
- Random Forest
- XGBoost

### Predictive performance

| Metric | Logistic Regression | Random Forest | XGBoost |
|---|---:|---:|---:|
| Accuracy | 85.56% | 84.44% | 85.37% |
| Precision | 31.57% | 29.89% | 31.67% |
| Recall | 51.76% | 54.22% | 54.03% |
| F1-score | 39.22% | 38.53% | 39.93% |
| ROC-AUC | 83.52% | 82.97% | 83.81% |

Classification thresholds were selected separately for each model.

**Observation:** XGBoost achieved the highest F1-score and ROC-AUC among the three evaluated models. However, precision remains relatively low across all models, which is an important limitation when interpreting positive healthcare risk predictions.

## 5. Explainable AI Methodology

### 5.1 SHAP

SHAP is used to investigate feature contributions to model predictions.

The implementation includes:

- SHAP feature attribution.
- Background-data sensitivity analysis.
- Patient-level explanation stability.
- Feature-ranking consistency.
- Correlation-aware SHAP analysis using a Partition Masker.

### 5.2 LIME

LIME is used to generate local surrogate explanations.

The implementation investigates:

- Local feature contributions.
- Repeated explanation experiments.
- Top-K feature consistency.
- Split-half stability analysis.
- Local surrogate fidelity.

### 5.3 Correlation-aware explainability

The framework investigates feature dependencies using:

- Correlation-aware feature perturbation.
- Local donor pool generation.
- Weighted Ridge-based correlation-aware LIME.
- Correlation-aware feature grouping.
- Grouped permutation analysis.

The feature grouping analysis identified 13 dependency groups containing 23 selected features.

### 5.4 Hybrid SHAP–LIME analysis

The hybrid explanation module examines agreement and disagreement between SHAP and LIME through:

- Feature attribution comparison.
- Spearman rank correlation.
- Top-5 feature overlap.
- Jaccard similarity.
- Consensus and disagreement feature analysis.

## 6. Explanation Stability Results

The following values are from the reported model-level explanation stability evaluation.

| Evaluation Measure | Logistic Regression | Random Forest | XGBoost |
|---|---:|---:|---:|
| SHAP Background Rank Correlation | 0.9413 | 0.9503 | 0.9394 |
| LIME Mean Rank Correlation | 0.7958 | 0.8997 | 0.7934 |
| SHAP Global Robustness | 0.9634 | 0.9860 | 0.9689 |
| Patient-level SHAP Stability | 0.9109 | 0.8927 | 0.8797 |
| LIME Local R² | 0.3334 | 0.5844 | 0.3445 |

Random Forest demonstrated stronger results across most reported stability measures, while Logistic Regression achieved the highest patient-level SHAP stability.

These metrics describe the reported experiments and should not be interpreted as proof of clinical validity.

## 7. Hybrid SHAP–LIME Results

| Metric | Logistic Regression | Random Forest | XGBoost |
|---|---:|---:|---:|
| SHAP–LIME Spearman Correlation | 0.5014 | 0.6388 | 0.4911 |
| Mean Top-5 Feature Overlap | 2.2667 | 2.4667 | 2.2667 |
| Mean Jaccard Similarity | 0.3036 | 0.3353 | 0.3147 |
| Mean Consensus Features | 2.2667 | 2.4667 | 2.2667 |
| Mean Disagreement Features | 5.4667 | 5.0667 | 5.4667 |

Random Forest showed the highest SHAP–LIME agreement among the evaluated models. Nevertheless, the results indicate partial rather than complete agreement between explanation methods.

## 8. Agentic AI Architecture

The framework implements a five-agent workflow using LangGraph and deterministic Python-based analytical tools.

The five agents are:

1. **Orchestrator Agent** – Coordinates the execution workflow.
2. **Prediction Agent** – Performs model-based prediction.
3. **Explanation Agent** – Generates and integrates explanations.
4. **Validation Agent** – Checks the generated results and validation conditions.
5. **Reporting Agent** – Organizes the outputs and reporting information.

The workflow coordinates prediction, SHAP and LIME explanation generation, hybrid explanation analysis, validation, and reporting.

The current documented implementation uses deterministic Python functions for analytical execution. LLM integration is not yet implemented.

## 9. Final Agent Workflow Audit

The final integrated audit was generated by Cell 62 of the research notebook.

### Workflow evaluation

| Evaluation Metric | Result |
|---|---:|
| Patient records evaluated | 30 |
| Successful executions | 30 |
| Failed executions | 0 |
| Workflows with validation warnings | 30 |
| Mean execution time | 2.1274 seconds |
| Mean LIME local R² | 0.3449 |
| Median LIME local R² | 0.3386 |
| Actual-predicted agreement | 26/30 (86.67%) |

**Important explanation-quality finding:** All 30 patient-level LIME R² values in this workflow audit were below 0.50. Although all workflows executed successfully, all 30 validation results contained warnings. This indicates that successful execution should not be confused with satisfactory local explanation fidelity.

### Cell 62 evidence consistency audit

| Audit Category | Verified Checks |
|---|---:|
| Numerical evidence | 15 |
| Hybrid evidence | 3 |
| Classwise reconciliation | 12 |
| CSV/JSON reconciliation | 3 |
| Historical Cell 45 checks | 6 |
| **Total verified checks** | **39** |

- Mismatches: 0
- Unverified checks: 0

The audit verifies consistency across saved experimental evidence. It does not independently establish clinical utility, causal relationships, external validity, or explanation faithfulness. No model training or explanation experiments were rerun during this audit.

Detailed audit reports are available in [`results/final_audit/`](results/final_audit/).

## 10. Key Research Findings

1. XGBoost achieved the highest F1-score and ROC-AUC in the reported predictive model comparison.
2. SHAP demonstrated relatively high feature-ranking stability.
3. Random Forest achieved comparatively stronger results across several reported explanation-stability measures.
4. SHAP and LIME showed partial agreement, supporting the need to examine both consensus and disagreement.
5. Correlation-aware feature grouping provides an additional perspective for investigating feature dependencies.
6. All 30 agent workflows completed successfully, but all generated validation warnings.
7. The low LIME local R² values in the 30-case workflow audit highlight an important limitation in local surrogate fidelity.

## 11. Research Limitations

The current implementation has the following limitations:

- Relatively low precision across the evaluated predictive models.
- Weak LIME local surrogate fidelity in the 30-case workflow audit.
- Partial agreement between SHAP and LIME.
- Limited agent workflow evaluation cohort of 30 records.
- Further investigation is required to establish explanation robustness and reliability.
- The consistency audit does not constitute independent experimental replication or clinical validation.
- LLM integration is not yet implemented in the documented agent workflow.

Further experiments, independent validation, and evaluation on additional cohorts are required before considering clinical applications.

## 12. Repository Structure

```text
explainable-ai-health-risk-prediction/
│
├── Agentic_Hybrid_XAI_Framework.ipynb
├── README.md
├── requirements.txt
├── installation.md
├── LICENSE
│
├── docs/
│   └── architecture.md
│
└── results/
    ├── figures/
    └── final_audit/
        ├── README.md
        ├── cell62_final_integrated_audit.json
        ├── cell62_final_integrated_audit.txt
        ├── cell62_final_agent_summary.csv
        ├── cell62_final_classwise_reconciliation.csv
        ├── cell62_final_hybrid_verification.csv
        ├── cell62_final_numerical_verification.csv
        ├── cell62_final_csv_json_audit.csv
        ├── cell62_final_csv_json_field_comparison.csv
        ├── cell62_final_historical_cell45_checks.csv
        └── cell62_final_limitations_register.csv
```

## 13. Technologies and Tools

- Python
- NumPy
- Pandas
- Scikit-learn
- XGBoost
- SHAP
- LIME
- Matplotlib
- Seaborn
- LangGraph
- Google Colab

## 14. Installation and Execution

1. Clone the repository:

```bash
git clone https://github.com/ddj3105/explainable-ai-health-risk-prediction.git
```

2. Navigate to the project directory:

```bash
cd explainable-ai-health-risk-prediction
```

3. Install the dependencies:

```bash
pip install -r requirements.txt
```

4. Open `Agentic_Hybrid_XAI_Framework.ipynb` in Google Colab or a compatible Jupyter environment.

5. Configure the dataset path and required execution environment according to the notebook and installation documentation.

6. Execute the notebook cells in the documented order.

Refer to [`docs/architecture.md`](docs/architecture.md) for the system architecture and [`docs/installation.md`](docs/installation.md) for additional setup guidance.

## 15. Research Disclaimer

This project is an academic research implementation intended for experimentation and educational purposes. It is not a clinically validated diagnostic system and must not be used as a substitute for professional medical advice or clinical decision-making.

## Author

**Digambar Dhananjay Jadhav**

M.Tech – Computer Science and Engineering

GitHub: https://github.com/ddj3105

---

*This repository documents an ongoing research implementation. Results and conclusions should be interpreted in the context of the stated experimental scope and limitations.*
