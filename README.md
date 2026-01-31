# MSCS 634 – Lab 1: Data Visualization, Preprocessing, and Statistical Analysis

## Purpose
This lab demonstrates how to load a dataset into a Pandas DataFrame, explore it with visualizations, clean and preprocess data, and perform statistical analysis using Jupyter Notebook.

## Dataset
**File:** `sales_data.csv`  
**Description:** A sample sales dataset containing order details such as date, category, region, sales, profit, and quantity.

## Visualizations & Key Insights
- **Pie Charts (Sales by Region):** Shows all the sales are distributed among different regions, with some regions contributing more significantly.
- **Line Plot (Sales over Time):** Sales fluctuate across dates, with certain days showing peaks in total sales.

## Preprocessing Decisions
- **Missing Values:** Detected missing values and handled them using mean replacement (numeric) and mode replacement (categorical), plus forward/backward fill where needed.
- **Outliers:** Used the IQR method to compute bounds and remove outliers from the Sales column.
- **Data Reduction:** Reduced data using random sampling and removed less relevant columns.
- **Scaling/Discretization:** Applied Min-Max scaling and Z-score standardization; discretized Sales into Low/Medium/High categories.

## Statistical Analysis Summary
- Used `.info()` and `.describe()` to understand structure and summary stats.
- Calculated central tendency (min, max, mean, median, mode).
- Calculated dispersion (range, quartiles, IQR, variance, standard deviation).
- Generated a correlation matrix to understand relationships between numeric variables (Sales and Profit showed positive correlation).

## Challenges / Notes
- Ensured all required screenshots were captured after running cells in order (Kernel → Restart & Run All).
- Verified preprocessing steps worked correctly before calculating final statistics.

## Repository Contents
- 'Lab-1.ipynb' – Jupyter Notebook with all steps
- 'sales_data.csv' – Dataset used for the lab
- 'Screenshots' – Required screenshots for submission
