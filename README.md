Customer Shopping Behavior Analysis

This project performs an in-depth analysis of a retail company's customer shopping behavior dataset. The goal is to understand purchasing
patterns, identify key trends, and provide actionable insights to help the company improve sales, customer engagement, and marketing strategies.


The analysis is conducted using Python, primarily with the pandas library for data manipulation and Matplotlib/Seaborn for visualization.

## Problem Statement

A leading retail company wants to better understand its customers' shopping behavior to improve sales, customer satisfaction, and long-term 
loyalty. The management team has noticed changes in purchasing patterns and is interested in what factors (e.g., discounts, reviews, season, demographics) 
drive consumer decisions.

Business Question:"How can the company leverage consumer shopping data to identify trends, improve customer engagement, and optimize marketing 
and product strategies?" 

-----

## Data Analysis Pipeline

The project follows a standard data analysis workflow:

1.  Data Ingestion: The initial data from `customer_shopping_behavior.csv` is loaded into a pandas DataFrame.
2.  Database Setup: An SQLite database (`customer_shopping_behavior.db`) is created, and the CSV data is loaded into a SQL table
      for persistence and scalability. The analysis then proceeds using a DataFrame read from this database.
3.  Data Cleaning:
      Missing Values: Handled 37 missing `Review Rating` values by imputing them with the median rating of their corresponding product `Category`.
      Redundancy: Identified that the `Promo Code Used` and `Discount Applied` columns were identical. The redundant `Promo Code Used` column was dropped.
4.  Feature Engineering:
      `age_group`: Created categorical age groups ('Young Adult', 'Adult', 'Middle-aged', 'Senior') from the numerical `Age` column.
      `customers_type`: Segmented customers into 'New' (1 purchase), 'Returning' (2-10 purchases), and 'Loyal' (\>10 purchases) based on the `Previous Purchases` column .
      `purchase_frequency_days`: Converted categorical data (e.g., 'Weekly', 'Monthly') into a numerical format representing days (e.g., 7, 30) .
5.  Analysis & Visualization:
       Used pandas to query and aggregate data to answer 10 specific business questions.
       Used Matplotlib and Seaborn to create visualizations (pie charts, bar charts, stacked bar charts) to illustrate the findings.
-----



##  Tools & Libraries

  * Python
  * Pandas: For data manipulation, aggregation, and analysis.
  * NumPy: For numerical operations.
  * SQLite3: For creating and connecting to the SQL database.
  * Matplotlib:For creating static charts and plots.
  * Seaborn:For enhanced statistical data visualization.

## How to Run This Project

1.  Clone the repository:
    ```sh
    git clone https://github.com/your-username/customer-shopping-analysis.git
    cd customer-shopping-analysis
    ```
2.  Install dependencies:
    ```sh
    pip install pandas numpy matplotlib seaborn
    ```
3.  Add the data:
       Place the `customer_shopping_behavior.csv` file in the root directory of the project.
4.  Run the analysis:
       Execute the Python script or Jupyter Notebook (e.g., `analysis.ipynb`) to perform the full analysis. The script will automatically create the `customer_shopping_behavior.db` file.
