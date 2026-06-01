
# 🎯 The Smart Upsell Initiative: Telecom Revenue Optimization

![Python](https://img.shields.io/badge/Python-3.10%2B-blue?logo=python&logoColor=white)
![Machine Learning](https://img.shields.io/badge/Machine%20Learning-XGBoost-red)
![Data Science](https://img.shields.io/badge/Data%20Science-Pandas%20%7C%20Scikit--Learn-yellow)
![Status](https://img.shields.io/badge/Status-Completed-success)

## 📌 Executive Summary
This repository contains the end-to-end Machine Learning pipeline and business strategy for the **GCI World Spring 2026 Final Assignment**. 

The project tackles the **"Plan Pressure"** phenomenon in the Egyptian telecommunications market. By proactively identifying customers who consistently exceed their base monthly limits, this predictive engine facilitates smooth tier upgrades (Upselling) before the customer experiences billing friction or churns.

### 💰 Quantified Business Impact
* **Revenue Lift:** Projected **1,080,000 EGP** in annual direct net-new billing revenue.
* **Cost Efficiency:** Slashed wasted outbound telemarketing spend by **37%** by abandoning mass SMS campaigns in favor of hyper-targeted consultative selling.
* **Conversion Rate:** Expected to rise from a standard 2-3% to **15%** for the targeted segment.

---

## 🔬 Technical Approach & Methodology

### 1. Data Preprocessing & EDA
* Analyzed volumetric consumption (`mou_Mean`) and revenue commitment (`rev_Mean`).
* Verified network stability (`drop_blk_Mean`) as an essential quality gate—excluding users with high dropped calls to protect Customer Satisfaction (CSAT).
* Handled highly imbalanced classes representing the non-buyer majority vs. the upgrader minority.

### 2. Model Selection & Architecture
* **Algorithm:** `XGBoost Classifier`
* **Imbalance Handling:** Optimized via strict class weight calibration (`scale_pos_weight = 7.33`).
* **Performance:** Achieved an elite discriminative capability with a **Test ROC-AUC of 0.8800**.

### 3. Threshold Optimization (The "Sweet Spot")
To maximize campaign efficiency and precision, the standard `0.5` probability threshold was mathematically shifted to **`0.685`**. 
* *Result:* This maximized the **F1-Score to 51.1%**, ensuring the operational budget is spent *only* on accounts holding the highest conversion certainty.

---

## 📊 Key Visualizations

*(Note: Upload your generated plots to a folder named `assets` in this repo to display them here)*

| Feature Importance | Threshold Optimization |
| :---: | :---: |
| <img src="https://github.com/user-attachments/assets/a1b013f7-2f08-4d1c-bc5d-00339bc7ea06" width="450" alt="Feature Importance" /> | <img src="https://github.com/user-attachments/assets/cc05cb35-665f-46a2-844e-5cd138b973eb" width="450" alt="F1 vs Threshold" /> |
| *Top drivers for customer upgrades: Revenue trajectory, Volumetric consumption, and Overall spending.* | *Finding the optimal decision threshold (0.685) to maximize precision.* |

---

## 📁 Repository Structure

```text
├── Omar_Elsheikh.ipynb                   # The complete, well-documented Jupyter Notebook (EDA, Training, Evaluation)
├── pipeline.py                           # Production-ready Python script with modular functions
├── Omar_Elsheikh.pdf                     # C-level Executive Presentation (Slide Deck)
├── assets/                               # Directory containing EDA and evaluation plots
└── README.md                             # Project overview and technical documentation
