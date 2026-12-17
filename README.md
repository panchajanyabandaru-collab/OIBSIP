# Exploratory Data Analysis (EDA) on Retail Sales Data

## Project Overview
This project performs Exploratory Data Analysis (EDA) on a retail sales dataset to identify sales trends, customer purchasing behaviour, and product category performance.

The objective is to extract meaningful insights from retail data using Python libraries and data visualization techniques.

## Objectives
- Analyze monthly and quarterly sales trends.
- Understand customer demographics and purchasing behaviour.
- Analyze product category performance.
- Identify correlations between numerical variables.
- Generate actionable business recommendations.

## Technologies Used
- Python 3.11.3
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook
- VS Code

## Project Structure
```text
DataAnalytics-L1-EDARetailSales/
│
├── data/
│   └── retail_sales_dataset.csv
│
├── notebooks/
│   └── Retail_Sales_EDA.ipynb
│
└── README.md
```

## Analysis Performed
1. Dataset loading and initial inspection.
2. Descriptive statistical analysis.
3. Monthly and quarterly sales trends.
4. Customer age group analysis.
5. Gender distribution and revenue analysis.
6. Product category quantity analysis.
7. Revenue by product category.
8. Correlation matrix and heatmap.
9. Revenue contribution by customer age group.
10. Business observations and recommendations.

## Key Findings
- Clothing recorded the highest quantity sold, with 894 units.
- Electronics generated the highest category revenue of 156,905.
- Middle-aged customers contributed the highest revenue of 139,660.
- Price per Unit and Total Amount showed a strong positive correlation of 0.85.

## Business Recommendations
- Focus on improving Electronics category sales and profitability.
- Develop targeted marketing campaigns for middle-aged customers.
- Introduce promotional strategies to improve Clothing sales.
- Use customer purchasing patterns to support better business decisions.

## Dataset Limitation
The dataset does not contain individual product names. Therefore, individual top-selling products could not be identified, and product performance was analyzed at the category level.

## How to Run the Project
1. Clone or download the repository.
2. Open the project folder in VS Code.
3. Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn jupyter openpyxl
```

4. Open `notebooks/Retail_Sales_EDA.ipynb`.
5. Run all notebook cells to view the analysis and visualizations.

## Author
**Panchajanya Bandaru**

Data Analytics Intern – Oasis Infobyte

## Internship Details
**Organization:** Oasis Infobyte  
**Track:** Data Analytics  
**Level:** Level 1  
**Task:** Task 1 – EDA on Retail Sales Data
