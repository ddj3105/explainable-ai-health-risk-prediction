
# System Architecture

## Agentic Hybrid Explainable AI Framework

```mermaid
flowchart TD
    A["BRFSS 2025 Dataset"] --> B["Data Preparation and Leakage Control"]

    B --> C["Machine Learning Models"]

    C --> C1["Logistic Regression"]
    C --> C2["Random Forest"]
    C --> C3["XGBoost"]

    C1 --> D
    C2 --> D
    C3 --> D

    subgraph LG["Five-Agent LangGraph Workflow"]
        D["Agent 1: Orchestrator Agent"]
        D --> E["Agent 2: Prediction Agent"]
        E --> F["Agent 3: Explanation Agent"]

        F --> G1["SHAP Explanations"]
        F --> G2["LIME Explanations"]

        G1 --> H["Normalized Equal-Weight SHAP-LIME Fusion"]
        G2 --> H

        H --> I["Agent 4: Validation Agent"]

        I --> J["Fidelity and Stability Checks"]
        J --> K["Consensus, Disagreement and Warnings"]

        K --> L["Agent 5: Reporting Agent"]
    end

    L --> M["Structured Explanation Report"]
    L --> N["Workflow Logs and Evaluation"]

    O["Correlation-Aware Feature Analysis"] --> P["Dependency Groups"]
    P --> Q["Grouped Permutation Analysis"]
