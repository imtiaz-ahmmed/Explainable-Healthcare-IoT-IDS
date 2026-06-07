# Explainable XGBoost-Based Multi-Class Intrusion Detection for Healthcare IoT Networks

## Overview

This repository contains the implementation and experimental notebook for the research paper:

**"Explainable XGBoost-Based Multi-Class Intrusion Detection for Healthcare IoT Networks"**

The study proposes an explainable machine learning framework for detecting cyberattacks in Healthcare Internet of Things (IoT) environments using the CICIoT2023 dataset. Three machine learning models were evaluated:

- Random Forest (RF)
- Extreme Gradient Boosting (XGBoost)
- Light Gradient Boosting Machine (LightGBM)

To improve transparency and interpretability, Feature Importance analysis and SHAP (SHapley Additive exPlanations) were incorporated.

---

## Dataset

The experiments were conducted using the **CICIoT2023** dataset.

Dataset Reference:

E. C. P. Neto et al., _"CICIoT2023: A Real-Time Dataset and Benchmark for Large-Scale Attacks in IoT Environment,"_ Sensors, 2023.

---

## Methodology

The proposed workflow consists of:

1. Dataset Loading
2. Data Preprocessing
3. Label Encoding
4. Dataset Sampling (100,000 Records)
5. Train-Test Split (80:20)
6. Model Training
   - Random Forest
   - XGBoost
   - LightGBM

7. Performance Evaluation
8. Feature Importance Analysis
9. SHAP-Based Explainability Analysis

---

## Experimental Results

| Model         | Accuracy (%) | Weighted F1-Score (%) |
| ------------- | -----------: | --------------------: |
| Random Forest |        98.02 |                 97.81 |
| XGBoost       |        99.08 |                 99.04 |
| LightGBM      |        57.06 |                 50.94 |

XGBoost achieved the highest classification performance and was selected for explainability analysis.

---

## Top Important Features

The most influential features identified by XGBoost include:

- ICMP
- fin_flag_number
- psh_flag_number
- syn_flag_number
- IAT
- Weight
- Protocol Type
- Rate

These features played a major role in distinguishing benign and malicious network traffic.

---

## Explainability

SHAP (SHapley Additive exPlanations) was used to provide both global and local interpretations of model predictions.

The explainability analysis confirmed that protocol-related features and TCP flag-based characteristics had the strongest impact on attack classification decisions.

---

## Requirements

Python 3.10+

Required Libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn xgboost lightgbm shap
```

---

## Reproducibility

The notebook contains the complete workflow used in the paper, including preprocessing, model training, performance evaluation, feature importance extraction, confusion matrix generation, and SHAP-based explainability analysis.

---

## Citation

If you use this repository in your research, please cite the associated paper:

**Explainable XGBoost-Based Multi-Class Intrusion Detection for Healthcare IoT Networks**

---

## License

This repository is provided for academic and research purposes.
