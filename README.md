# Network Intrusion Detection and Threat Analysis

A data analytics and machine learning workflow analyzing network traffic from the **UNSW-NB15** dataset to distinguish normal network connections from cyberattacks.

## Project Overview
- **Goal:** Explore network connection patterns, analyze class and protocol shifts across datasets, and evaluate supervised machine learning models for binary intrusion detection (`Normal` vs. `Attack`).
- **Dataset:** UNSW-NB15 (`175,341` training records and `82,332` testing records across 45 features).
- **Tools & Libraries:** Python, Pandas, NumPy, Matplotlib, Seaborn, Plotly, Scikit-learn, Google Colab.

## Key Findings
- **Dataset Shift & Class Imbalance:** Attack traffic represents `68.1%` of the training set versus `55.1%` of the testing set, alongside notable protocol shifts (TCP increases from ~45% to ~52% in testing).
- **Top Predictive Features:** Source Time-to-Live (`sttl`), connection state TTL (`ct_state_ttl`), and connection `rate` are the strongest predictors of malicious traffic.
- **Model Comparison:**
  - **Random Forest Classifier:** **90.41% accuracy** (`97%` attack recall, `87%` attack precision, ~18% false-positive rate on normal traffic).
  - **Decision Tree Classifier:** **88.98% accuracy** (`96%` attack recall, `86%` attack precision).

## Repository Contents
- `Network_Intrusion_Analysis.ipynb`: Complete end-to-end notebook covering ETL, exploratory data analysis, 11 static and interactive visualizations, leak-free `ColumnTransformer` preprocessing pipelines, model training, evaluation, and limitations.

## How to Run
1. Click the **Open in Colab** badge at the top of `Network_Intrusion_Analysis.ipynb` (or open locally in Jupyter Notebook).
2. Download the UNSW-NB15 CSV files (`UNSW_NB15_training-set.csv` and `UNSW_NB15_testing-set.csv`) from UNSW Canberra Cyber / Kaggle and place them in `/content` (or update `DATA_DIR` in the data-loading cell).
3. Run all cells top-to-bottom. *(Note: Interactive Plotly charts render dynamically when opened in Google Colab or Jupyter).*

## References & Attributions
- Moustafa, Nour, and Jill Slay. *"UNSW-NB15: a comprehensive data set for network intrusion detection systems (UNSW-NB15 network data set)."* 2015 Military Communications and Information Systems Conference (MilCIS), IEEE, 2015.https://research.unsw.edu.au/projects/unsw-nb15-dataset

## Project Presentation
