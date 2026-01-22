# Credit Risk Detection & Predictive Underwriting
Project Overview<br>
This repository presents a machine learning-based approach to credit risk management. By analyzing historical financial data and borrower behavior, the system predicts the probability of default, enabling platforms to maintain market integrity and minimize capital loss through proactive underwriting.<br>

Methodology & Strategy<br>
1. Data Integrity & Preparation
The foundation of the model relies on a clean, standardized data pipeline.

Feature Refinement: Irrelevant administrative data (IDs, regional codes) were removed to prevent noise.

Missing Value Strategy: Utilized median imputation to handle data gaps without skewing the overall distribution.

Normalization: Applied Z-score standardization to ensure that high-value features (like Annual Income) do not overshadow critical binary or small-scale features.

2. The Predictive Engine
The system utilizes an XGBoost classification model, specifically tuned for the financial sector’s unique costs.

Sensitivity Tuning: The model uses a custom probability threshold of 0.3.

The Goal: In credit risk, missing a potential defaulter is far more costly than a false alarm. This lower threshold increases the Recall for high-risk individuals, acting as an early-warning system.

Key Drivers: Analysis identified Debt-to-Income (DTI), Credit Utilization, and FICO scores as the primary indicators of potential default.

