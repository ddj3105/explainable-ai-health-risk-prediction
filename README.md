
# Agentic Hybrid Explainable AI Framework for Healthcare Prediction

## Project Overview

This project focuses on the design and development of an Agentic Hybrid Explainable Artificial Intelligence (XAI) framework for healthcare prediction using the CDC Behavioral Risk Factor Surveillance System (BRFSS) 2025 dataset.

The framework combines Machine Learning models, stability-aware explanations, correlation-aware explainability techniques, and intelligent agent-based workflows to improve the reliability, transparency, and interpretability of AI-based healthcare predictions.

## Research Objectives

1. Develop and evaluate stability-aware SHAP and LIME explanations for healthcare prediction models.
2. Develop correlation-aware explainability techniques to generate more realistic and meaningful feature explanations.

## Dataset

**Dataset:** CDC Behavioral Risk Factor Surveillance System (BRFSS) 2025

**Source:** Centers for Disease Control and Prevention (CDC)

- Domain: Public health and healthcare risk prediction
- Data type: Structured health survey data
- Application: Machine Learning-based healthcare prediction
- Dataset preprocessing and feature selection: Documented in the implementation notebook.

Dataset source:
https://www.cdc.gov/brfss/

## Machine Learning Models

- Logistic Regression
- Random Forest
- XGBoost

## Explainable AI Techniques

### 1. Stability-Aware Explainability

- SHAP
- LIME
- Repeated explanation experiments
- Top-K feature consistency
- Split-half stability analysis
- Statistical significance testing

### 2. Correlation-Aware Explainability

- Correlation-aware feature perturbation
- Local donor pool generation
- Weighted Ridge-based correlation-aware LIME
- SHAP Partition Masker


## Agentic AI Architecture

The framework implements a five-agent workflow using LangGraph and deterministic Python-based tools.

The five agents are:

1. Orchestrator Agent
2. Prediction Agent
3. Explanation Agent
4. Validation Agent
5. Reporting Agent

The workflow coordinates machine learning predictions, SHAP and LIME explanations, hybrid explanation generation, validation, and reporting.

The current implementation uses deterministic Python functions for analytical execution. LLM integration is not yet implemented.


## Technologies and Tools

- Python
- NumPy
- Pandas
- Scikit-learn
- XGBoost
- SHAP
- LIME
- Matplotlib
- Seaborn
- Google Colab
- LangGraph (agent orchestration, where implemented)

## Evaluation

The framework investigates:

- Predictive model performance
- Explanation stability
- Feature importance consistency
- Correlation-aware explanation quality
- Statistical significance of explanation differences

Numerical evaluation results will be documented after final validation.

## Project Implementation

The primary implementation is developed using Python in Google Colab.

The notebook includes dataset preprocessing, machine learning model development, explanation generation, stability analysis, and correlation-aware explainability experiments.

## Applications

- Healthcare risk prediction research
- Explainable Artificial Intelligence
- Trustworthy Machine Learning
- Stability analysis of AI explanations
- Intelligent healthcare decision-support research

## Disclaimer

This project is intended for academic and research purposes only. It is not a clinically validated diagnostic system and must not be used as a substitute for professional medical advice.

## Author

**Digambar Dhananjay Jadhav**

M.Tech – Computer Science and Engineering

GitHub: https://github.com/ddj3105

---

# Experimental Results and Visualizations

This section presents the experimental findings of the Agentic Hybrid Explainable AI Framework evaluated using the CDC Behavioral Risk Factor Surveillance System (BRFSS) 2025 dataset.

## 1. Predictive Model Performance

Three machine learning models were evaluated:

- Logistic Regression
- Random Forest
- XGBoost

| Metric | Logistic Regression | Random Forest | XGBoost |
|---|---:|---:|---:|
| Accuracy | 85.56% | 84.44% | 85.37% |
| Precision | 31.57% | 29.89% | 31.67% |
| Recall | 51.76% | 54.22% | 54.03% |
| F1-score | 39.22% | 38.53% | 39.93% |
| ROC-AUC | 83.52% | 82.97% | 83.81% |

Classification thresholds were selected separately for each model.

![Model Performance](results/figures/BRFSS_2025_Model_Performance_Selected_Thresholds.png)

## 2. SHAP and LIME Explanation Stability

The framework evaluates explanation consistency using SHAP and LIME.

| Evaluation Measure | Logistic Regression | Random Forest | XGBoost |
|---|---:|---:|---:|
| SHAP Background Rank Correlation | 0.9413 | 0.9503 | 0.9394 |
| LIME Mean Rank Correlation | 0.7958 | 0.8997 | 0.7934 |
| SHAP Global Robustness | 0.9634 | 0.9860 | 0.9689 |
| Patient-level SHAP Stability | 0.9109 | 0.8927 | 0.8797 |
| LIME Local R² | 0.3334 | 0.5844 | 0.3445 |

![SHAP LIME Stability](results/figures/BRFSS_2025_SHAP_LIME_Stability.png)

Random Forest demonstrated the strongest results across most reported stability measures, while Logistic Regression achieved the highest patient-level SHAP stability.

## 3. Hybrid SHAP-LIME Explanation Analysis

The hybrid explanation module examines the agreement and disagreement between SHAP and LIME.

| Metric | Logistic Regression | Random Forest | XGBoost |
|---|---:|---:|---:|
| SHAP-LIME Spearman Correlation | 0.5014 | 0.6388 | 0.4911 |
| Mean Top-5 Feature Overlap | 2.2667 | 2.4667 | 2.2667 |
| Mean Jaccard Similarity | 0.3036 | 0.3353 | 0.3147 |
| Mean Consensus Features | 2.2667 | 2.4667 | 2.2667 |
| Mean Disagreement Features | 5.4667 | 5.0667 | 5.4667 |

![Hybrid Agreement](results/figures/BRFSS_2025_Hybrid_XAI_Agreement.png)

![Feature Overlap](results/figures/BRFSS_2025_Hybrid_XAI_Feature_Overlap.png)

Random Forest demonstrated the highest agreement between SHAP and LIME among the evaluated models. However, the results indicate partial rather than complete agreement.

## 4. Correlation-Aware Feature Analysis

The feature grouping analysis identified 13 dependency groups containing 23 selected features.

![Feature Groups](results/figures/BRFSS_2025_Correlation_Group_Feature_Counts.png)

![Feature Association](results/figures/BRFSS_2025_Correlation_Group_Association.png)

Grouped permutation analysis was also performed for DG01.

![Grouped Permutation](results/figures/BRFSS_2025_Grouped_Permutation_DG01.png)

![Ranking Consistency](results/figures/BRFSS_2025_Grouped_Permutation_Rank_Consistency.png)

The analysis examines feature dependencies and the consistency of PR-AUC and ROC-AUC rankings under the evaluated grouped perturbations.

## 5. Agentic Workflow Evaluation

The hybrid multi-agent workflow was evaluated using a 30-patient explanation cohort.

| Evaluation Metric | Result |
|---|---:|
| Total Workflows | 30 |
| Successful Executions | 30 |
| Failed Executions | 0 |
| Workflows with Warnings | 30 |
| Mean Execution Time | 2.1274 seconds |
| Mean LIME Local R² | 0.3449 |
| Actual-Predicted Agreement | 86.67% (26/30) |

![Agent Workflow Outcomes](results/figures/BRFSS_2025_Agent_Workflow_Outcomes.png)

![Agent Explanation Fidelity](results/figures/BRFSS_2025_Agent_LIME_Fidelity_Agreement.png)

All workflows completed successfully, but all received LIME local-fidelity warnings. This highlights the need for further improvement in explanation quality.

## 6. Key Research Findings

1. XGBoost achieved the highest F1-score and ROC-AUC among the evaluated models at their selected thresholds.
2. SHAP explanations demonstrated relatively high feature-ranking stability.
3. Random Forest achieved comparatively stronger LIME local fidelity.
4. SHAP and LIME exhibited partial agreement, highlighting the importance of hybrid explanation analysis.
5. Correlation-aware feature grouping provides an additional perspective for examining feature dependencies.
6. The agent workflow demonstrated successful execution, but explanation fidelity remains a limitation.

## 7. Research Limitations

- Low precision across the evaluated predictive models.
- Weak LIME local surrogate fidelity for the evaluated models.
- Partial agreement between SHAP and LIME explanations.
- Limited workflow evaluation cohort of 30 cases.
- Grouped permutation results reported for DG01 in the consolidated results.

These findings require further investigation and independent validation before considering clinical applications.

## 8. Project Resources

- [Research Notebook](Agentic_Hybrid_XAI_Framework.ipynb)
- [Experimental Results](results/)
- [Results Documentation](results/README.md)
- [Project Requirements](requirements.txt)

## Disclaimer

This project is an academic research implementation. It is not a clinically validated diagnostic system and should not be used as a substitute for professional medical advice.

---

**Author:** Digambar Dhananjay Jadhav

## System Architecture

The proposed framework uses a five-agent LangGraph workflow to integrate machine learning prediction, hybrid explainability, validation and automated reporting.

**Architecture Diagram:** [View Five-Agent System Architecture](docs/architecture.md)

### Workflow Components
1. Orchestrator Agent
2. Prediction Agent
3. Explanation Agent
4. Validation Agent
5. Reporting Agent

The framework integrates SHAP and LIME explanations using normalized feature-attribution fusion while retaining consensus and disagreement information.

**GitHub:** [ddj3105](https://github.com/ddj3105)

**LinkedIn:** [Digambar Jadhav](https://www.linkedin.com/in/digambar-jadhav-2085b23a2/)

LinkedIn: https://www.linkedin.com/in/digambar-jadhav-2085b23a2


## Documentation

- [System Architecture](docs/architecture.md)
- [Installation and Execution Guide](docs/installation.md)
- [Experimental Results](results/README.md)
