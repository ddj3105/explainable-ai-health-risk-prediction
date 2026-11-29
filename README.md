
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

LinkedIn: https://www.linkedin.com/in/digambar-jadhav-2085b23a2
