# Online Retail Customer Segmentation & Spending Prediction

## Project Overview

This project analyzes online retail transaction data to understand customer purchasing behavior, identify valuable customer segments, and predict future customer spending.

Using data analytics and machine learning techniques, the project explores customer patterns and generates insights that can support data-driven business decisions.

## Objectives

- Analyze retail sales and customer purchasing behavior.
- Perform data cleaning and exploratory data analysis.
- Segment customers using RFM analysis and K-Means clustering.
- Visualize customer segments through interactive 3D visualization.
- Predict customer spending over a future three-month period.
- Evaluate model performance and develop business recommendations.

## Technologies Used

- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Plotly
- Scikit-learn
- Google Colab / Jupyter Notebook

## Methodology

1. Data loading and preprocessing
2. Exploratory data analysis (EDA)
3. Sales and customer behavior analysis
4. RFM feature engineering
5. Customer segmentation using K-Means
6. Future spending prediction using Random Forest Regression
7. Model evaluation and comparison
8. Business insights and recommendations

## Key Results

- Analyzed 541,909 original transaction records.
- Retained 397,884 records after cleaning.
- Identified 4,338 unique customers in the cleaned dataset.
- Segmented customers into three groups using K-Means.
- Developed a Random Forest model to predict three-month future customer spending.

### Prediction Model Performance

| Metric | Result |
|---|---:|
| MAE | £712.83 |
| RMSE | £4,619.40 |
| R² Score | 0.4778 |

The model achieved approximately 28.5% lower MAE than the median-spending baseline.

## Business Insights

The analysis identified three customer segments:

- High-Value Active Customers
- Regular Customers
- Low-Value Less-Recent Customers

High-value active customers represented approximately 16.6% of the historical customer base but generated approximately 62.1% of future revenue during the evaluation period.

The findings can help businesses prioritize customer retention, targeted promotions, and customer reactivation strategies.

## Limitations

- The dataset covers approximately one year of transactions.
- Spending prediction covers a fixed three-month period, not customer lifetime value (CLV).
- Model evaluation uses one historical prediction window and a random customer-level train-test split.
- The model is less reliable when predicting unusually high customer spending.

## Dataset

**Online Retail Dataset — UCI Machine Learning Repository**

The original Excel dataset is included in this repository:

`data/Online Retail.xlsx`

Source: https://archive.ics.uci.edu/dataset/352/online+retail

Dataset provided by the UCI Machine Learning Repository. Licensed under CC BY 4.0. Please refer to the original source for attribution and licence details.

## How to Run

1. Clone or download this repository.
2. Make sure `Online Retail.xlsx` is inside the `data` folder.
3. Install the required dependencies:

   `pip install -r requirements.txt`

4. Open `online_retail_customer_segmentation.ipynb` in Jupyter Notebook or Google Colab.
5. Run the notebook cells sequentially.

## About Me

I'm a Computer Science student interested in Data Analytics, Machine Learning, and Artificial Intelligence.

This project is part of my learning journey, where I applied Python and machine learning techniques to a real-world retail dataset.
