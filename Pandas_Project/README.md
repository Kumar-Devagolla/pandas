# Online Retail Analysis Project

This project analyzes an Online Retail dataset using Python, Pandas, and data visualization libraries. It includes data cleaning, feature engineering, exploratory data analysis, revenue insights, customer behavior analysis, and category-based performance.

## 📂 Project Contents
- **Online_retail_project.ipynb** — Main Jupyter Notebook containing complete analysis.
- **pivot_task_100.xlsx** — Pivot table output generated from category–country revenue summarization.
- **README.md** — Overview of project workflow and key insights.

## 🔍 Key Analysis Performed
### 1. **Data Cleaning**
- Handled missing values in `CustomerID` and `Description`
- Removed cancelled/returned orders (negative quantities)
- Ensured correct datatypes (`InvoiceDate`, `Quantity`, `UnitPrice`)

### 2. **Feature Engineering**
- Created `TotalPrice = Quantity * UnitPrice`
- Extracted Month, Year, Day, and Hour from `InvoiceDate`

### 3. **Exploratory Data Analysis (EDA)**
- Revenue trends monthly and yearly
- Top countries by sales
- Most frequently purchased products
- Revenue contribution by product categories (after merging with custom category dataset)

### 4. **Customer Insights**
- Total revenue by Membership Level
- Frequency of purchase patterns
- High-value customers (based on RFM-related logic)

### 5. **Category‑Wise Analysis**
- Custom-made product category file merged with sales
- Revenue pivot by Country × Category
- Visualized category‑wise revenue distribution

### 6. **Visualizations Used**
- Line charts  
- Bar charts  
- Pivot tables  
- Subplots for comparative analysis  

All visualizations built using **Matplotlib & Seaborn**.

---

## 🛠️ Technologies Used
- **Python**
- **Pandas**
- **NumPy**
- **Matplotlib**
- **Seaborn**
- **Jupyter Notebook**
- **Excel (for data export)**

---

## 📘 How to Run the Project
1. Install required libraries:
   ```bash
   pip install pandas numpy matplotlib seaborn openpyxl
   ```
2. Open the notebook:
   ```bash
   jupyter notebook Online_retail_project.ipynb
   ```
3. Run all cells to generate analysis outputs.

---

## 📊 Outputs Generated
- `pivot_task_100.xlsx` — Country × Category revenue pivot
- Multiple graphs (sales trends, category analysis, etc.)
- Cleaned datasets created during analysis

---

## ✨ Summary
This project provides a complete end‑to‑end analysis of Online Retail data including:
- Cleaning
- Transformation
- Merging
- Aggregations
- Visualization
- Insights for business decisions

---

## 📞 Contact
For improvements or queries, feel free to connect!
