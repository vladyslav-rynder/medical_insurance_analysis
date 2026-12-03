# Medical Insurance Cost Prediction

End-to-end Data Science project analyzing individual medical insurance costs (`insurance.csv`) and predicting annual charges using `scikit-learn` pipelines.

## Key Findings
- **Smoking is the #1 cost driver:** Median annual charges for smokers are **3.5–4x higher** than for non-smokers.
- **Obesity + Smoking Synergy (`BMI ≥ 30`):** Crossing the `BMI = 30` threshold as a smoker doubles median costs from ~$21k to **$40k+**. Adding the `is_obese_smoker` interaction feature boosted linear model accuracy to tree-ensemble levels.
- **Age Progression:** Costs grow linearly by ~$250–$270 per year of age, while `sex` and `region` have negligible impact (<1%).

![Median Charges by BMI and Smoking](charts/charges_by_bmi_smoker.png)

## Model Results (20% Test Split)

| Model | MAE ($) | RMSE ($) | $R^2$ Score |
| :--- | :---: | :---: | :---: |
| **Linear Regression** | $2,391.56 | **$4,163.41** | **0.9057** |
| **Gradient Boosting** | $2,440.57 | $4,184.12 | 0.9047 |
| **Random Forest** | **$2,389.09** | $4,240.51 | 0.9021 |

![Feature Importance](charts/feature_importance.png)

## Business Recommendations
1. **Dynamic Underwriting:** Apply a combined risk multiplier for `smoker = yes` + `BMI ≥ 30`.
2. **Preventive Incentives:** Offer smoking cessation and weight management discounts to high-risk clients.
3. **Simplified Quote Funnel:** Ask only for **age, BMI, and smoking status** in quick online calculators.

## Project Structure
```text
├── data/insurance.csv             # Dataset
├── charts/                        # Exported visualisations
├── notebooks/insurance_analysis.ipynb
├── requirements.txt
└── README.md

## Quick Start

1. Clone the repository and navigate to the project directory:
   ```bash
   git clone https://github.com/vladyslav-rynder/medical_insurance_analysis.git
   cd medical-insurance-cost-prediction
   ```

2. Create and activate a virtual environment:
   ```bash
   python -m venv .venv
   source .venv/bin/activate  # On Windows: .venv\Scripts\activate
   ```

3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

4. Launch Jupyter Notebook and open `notebooks/insurance_analysis.ipynb`:
   ```bash
   jupyter notebook
   ```
````[cite: 1]