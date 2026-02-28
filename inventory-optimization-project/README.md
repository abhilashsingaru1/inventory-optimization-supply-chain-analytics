# Inventory Optimization & Demand Forecasting  
### End-to-End Supply Chain Analytics Project

---

## Business Problem

Retail companies constantly balance two costly risks:

• **Stockouts → lost sales & poor customer experience**  
• **Excess inventory → high holding cost & cash tied up**

The goal of this project is to build a **data-driven inventory decision framework** that helps supply chain teams:

1. Forecast product demand  
2. Calculate safety stock & reorder points  
3. Quantify the financial trade-off of inventory policies  

This project simulates how a real company would analyze and optimize its inventory strategy.

---

## Dataset

**Retail Store Inventory Forecasting Dataset (Kaggle)**

The dataset contains **73,100 daily store–product observations** including:

- Inventory levels  
- Units sold & ordered  
- Demand forecast  
- Price & discount  
- Weather & seasonality  
- Promotions  
- Competitor pricing  

Project structure follows real industry workflow:
data/raw → raw dataset
data/processed → cleaned & final outputs


---

## Project Workflow (End-to-End Analytics)

---

### 1️⃣ Data Audit & Cleaning  
Notebook: `01_data_audit.ipynb`

Key tasks:
- Standardized column names
- Parsed dates
- Validated dataset grain (store–product–day)
- Checked missing values & duplicates

Output dataset: data/processed/inventory_cleaned_step01.csv



---

### 2️⃣ Inventory Health Analysis (EDA)  
Notebook: `02_eda_inventory_health.ipynb`

We explored:

• Daily demand trends  
• Overstock patterns by category & region  
• Promotion impact on sales  
• Price vs demand relationship  

Saved visualizations:

![Daily Sales](reports/figures/01_daily_sales_trend.png)

![Overstock Category](reports/figures/02_overstock_by_category.png)

![Overstock Region](reports/figures/03_overstock_by_region.png)

![Promotion vs Sales](reports/figures/04_promo_vs_no_promo_sales.png)

![Price vs Demand](reports/figures/05_price_vs_demand.png)

Key insight:
The company appears to operate a **lean inventory strategy**.

---

### 3️⃣ Demand Forecasting Model  
Notebook: `03_feature_engineering_forecasting.ipynb`

Feature engineering included:

• Lag demand features (1, 7, 30 days)  
• Rolling demand averages  
• Calendar features (week, month, weekday)  

Model used:
**Random Forest Regressor**

Model performance:
- **MAE:** ~79 units  
- **RMSE:** ~99 units  

Feature importance:

![Feature Importance](reports/figures/06_feature_importance.png)

Key insight:
Recent demand signals dominate forecasting accuracy.

---

### 4️⃣ Inventory Optimization  
Notebook: `04_inventory_optimization.ipynb`

We calculated:

• Safety Stock  
• Reorder Point (ROP)  
• SKU-level inventory gap  

Result:
👉 **100% of SKUs are below the reorder point required for a 95% service level**

This means the company is operating an **extremely lean inventory strategy.**

---

### 5️⃣ Financial Impact Simulation

We estimated the financial trade-off between:
- Stockouts (lost profit)
- Holding more inventory (carrying cost)

**Annual estimates:**

| Metric | Value |
|---|---|
| Lost profit due to stockouts | **$786K** |
| Holding cost if optimized | **$1.27M** |
| Net impact of 95% service level | **–$489K** |

### Final Business Insight

Increasing inventory to a 95% service level would **reduce profitability**.

This suggests the company is **intentionally operating a lean inventory strategy**.

---

## Final Recommendation

Instead of increasing inventory across all SKUs:

• Increase service level for **A-class products**  
• Maintain lean inventory for **B and C products**  
• Implement **selective, data-driven inventory optimization**

This balances customer service and cost efficiency.

---

## Final Deliverable (Manager-Ready Output)

SKU-level reorder policy:
data/processed/inventory_reorder_recommendations.csv



This file contains:
- Safety stock
- Reorder point
- ABC classification
- Inventory gap
- Recommended action

---

## Tech Stack

Python • Pandas • NumPy • Scikit-Learn • Matplotlib • Statsmodels

---

## How to Run the Project

```bash
python3 -m venv .venv
source .venv/bin/activate
python3 -m pip install -r requirements.txt


