# Superstore Sales EDA & Automated Reporting (Python)

An end-to-end **Exploratory Data Analysis (EDA)** and automated KPI reporting pipeline in Python built on `Sample_Superstore_2019.xls` (**9,994 order records** across the `Orders`, `People`, and `Returns` sheets).

Developed by **Mazen Barhoma** as the **Python Mini-Project** in the **Digital Egypt Pioneers Initiative (DEPI) — Data Analysis Track**.

---

## Verified KPI Summary

*(Computed on the cleaned dataset after IQR-based outlier capping on `Sales` `[-271.71, 498.93]` and `Profit` `[-39.72, 70.82]`.)*

| Metric | Value |
| :--- | :--- |
| **Total Sales** | `$1,401,969.37` |
| **Total Profit** | `$160,583.73` |
| **Average Profit Margin** | `11.45%` |
| **Total Orders** | `5,009` |
| **Average Order Value** | `$279.89` |
| **Top Category by Sales** | `Office Supplies` |

---

## OOP Pipeline Architecture

The notebook (`Mazen_Python_Mini_Project.ipynb`) organizes the workflow into five modular classes:

1. **`DataCleaner`**: Standardizes column names (`_` formatting), imputes the 11 missing `Postal_Code` rows (`5401`), checks/removes duplicates, and applies IQR capping to `Sales` (`1,167` outliers) and `Profit` (`1,881` outliers) via a single `clean_all` pipeline.
2. **`FeatureEngineer`**: Adds three analytical columns to produce `final_df`:
   - `profit_margin` (`Profit / Sales * 100`)
   - `shipping_duration` (`(Ship_Date - Order_Date).dt.days`)
   - `sales_performance` (`Low`, `Medium`, `High` bins via `pd.cut`)
3. **`EDA`**: Generates and exports 8 high-resolution (`300 dpi`) visualizations into `charts/`.
4. **`KPI_report`**: Prints an automated executive KPI summary from the processed dataframe.
5. **`data_exporter`**: Exports the cleaned, feature-engineered dataset (`9,994 rows × 24 columns`) to `Cleaned_SuperStore_Data.csv`.

---

## Visual EDA Highlights

### Regional Sales & Profit
**West** leads both Total Sales and Total Profit, followed by **East**, while **Central** generates more sales than **South** yet trails South in total profit.

![Sales and Profit by Region](charts/sales_and_profit_by_region.png)

### Sales vs. Profit by Category
**Office Supplies** leads both sales and profit, **Furniture** achieves comparable sales volume with noticeably thinner profit, and **Technology** delivers solid profit relative to its sales volume.

![Sales vs Profit by Category](charts/sales_vs_profit_by_category.png)

### Impact of Discount on Sales & Correlation Structure
Higher discount tiers (`0.6–0.8`) coincide with sharply lower sales per transaction and a `-0.50` correlation between `Discount` and `Profit`, while `Sales` and `Profit` show a `+0.45` positive correlation after outlier capping.

![Impact of Discount on Sales](charts/discount_vs_sales.png)

![Correlation Heatmap](charts/correlation_heatmap.png)

### Top Products & Top Customers
**SAFCO Arco Folding Chair** leads the top 5 products by capped sales, while **Clay Ludtke** and **Seth Vernon** top the 10 highest-revenue customers (`12` and `10` orders respectively).

![Top 5 Products by Sales](charts/top_products.png)

![Top 10 Customers by Sales](charts/top_customers.png)

---

## Repository Structure

```text
.
├── Mazen_Python_Mini_Project.ipynb  # Main OOP EDA & reporting notebook
├── Sample_Superstore_2019.xls       # Raw Excel workbook (Orders, People, Returns)
├── Cleaned_SuperStore_Data.csv      # Cleaned & feature-engineered dataset (9,994 x 24)
├── charts/                          # 8 exported 300-DPI PNG charts
├── requirements.txt                 # Python package dependencies
├── .gitignore
└── README.md
```

### How to Run
1. Clone the repository and install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
2. Open `Mazen_Python_Mini_Project.ipynb` in Jupyter / VS Code and run all cells top to bottom.

---

## Author

**Mazen Barhoma**  
Software Engineering Student & Data Analyst — DEPI Data Analysis Track (Python Mini-Project)
