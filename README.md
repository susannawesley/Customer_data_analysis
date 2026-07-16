# Customer Shopping Behaviour Analysis

## Overview

This project demonstrates an end-to-end Data Analytics workflow using Python, PostgreSQL, SQL, and Power BI. The objective is to analyze customer shopping behavior, identify purchasing patterns, and present meaningful business insights through an interactive dashboard.

The project covers the complete analytics pipeline, from data loading and preprocessing to visualization and reporting.

---

## Dataset

The dataset contains customer shopping behavior information, including demographic details and purchase-related attributes.

### Features
- Customer ID
- Age
- Gender
- Category
- Purchase Amount
- Payment Method
- Shopping Mall
- Other customer-related attributes

---

## Tools & Technologies

- **Python**
  - Pandas
  - NumPy
  - Matplotlib
  - Seaborn

- **PostgreSQL**
  - Database creation
  - Data storage
  - SQL querying

- **Power BI**
  - Interactive dashboard
  - Data visualization
  - Business reporting

- **Jupyter Notebook**
  - Data analysis and documentation

---

## Project Workflow

### 1. Data Loading
- Imported the dataset using Pandas.
- Verified dataset structure and data types.

### 2. Exploratory Data Analysis (EDA)
- Explored the dataset.
- Generated descriptive statistics.
- Identified trends and distributions.
- Visualized customer behavior using charts.

### 3. Data Cleaning
- Checked for missing values.
- Removed duplicate records.
- Corrected data types.
- Prepared clean data for analysis.

### 4. PostgreSQL & SQL Analysis
- Created a PostgreSQL database.
- Imported the cleaned dataset.
- Executed SQL queries to analyze:
  - Customer demographics
  - Sales performance
  - Purchase trends
  - Category-wise analysis
  - Payment method distribution

### 5. Power BI Dashboard
Designed an interactive dashboard featuring:
- Total Sales
- Total Customers
- Average Purchase Value
- Sales by Category
- Gender Distribution
- Age Group Analysis
- Payment Method Analysis
- Shopping Mall Performance
- Interactive filters and slicers

### 6. Business Report
Summarized the analysis into a report highlighting key findings and actionable insights.

---

## Dashboard

The Power BI dashboard provides an interactive view of customer shopping behavior, enabling users to explore sales performance, customer demographics, and purchasing trends through dynamic visualizations.

---

## Key Results

- Identified top-performing product categories.
- Analyzed customer purchasing patterns.
- Compared spending across different demographics.
- Evaluated preferred payment methods.
- Generated business insights to support data-driven decision making.

---

## Project Structure

```
Customer-Shopping-Behaviour-Analysis/
│
├── data/
│   └── customer_shopping_behavior.csv
│
├── notebooks/
│   └── analysis.ipynb
│
├── sql/
│   └── queries.sql
│
├── powerbi/
│   └── Customer_Shopping_Dashboard.pbix
│
├── report/
│   └── Project_Report.pdf
│
├── images/
│   └── dashboard.png
│
└── README.md
```

---

## How to Run

### 1. Clone the repository

```bash
git clone https://github.com/yourusername/Customer-Shopping-Behaviour-Analysis.git
```

### 2. Install the required Python libraries

```bash
pip install pandas numpy matplotlib seaborn psycopg2 sqlalchemy
```

### 3. Open the Jupyter Notebook

Run the notebook to:
- Load the dataset
- Perform EDA
- Clean the data

### 4. Import the cleaned dataset into PostgreSQL

- Create a PostgreSQL database.
- Import the CSV file.
- Execute the SQL queries provided in the `sql` folder.

### 5. Open the Power BI Dashboard

Open the `.pbix` file using Power BI Desktop and refresh the data connection if required.

---

## Skills Demonstrated

- Data Cleaning
- Exploratory Data Analysis (EDA)
- Data Visualization
- SQL Querying
- PostgreSQL Database Management
- Dashboard Development
- Business Intelligence
- Reporting
- Python Programming

---

## Future Enhancements

- Build predictive models for customer purchase behavior.
- Add sales forecasting.
- Deploy the dashboard to Power BI Service.
- Automate the ETL pipeline.

---

## Author

**Susanna Wesley**

Aspiring Data Analyst | Python | SQL | PostgreSQL | Power BI | Data Visualization
