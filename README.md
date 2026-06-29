# Retail Customer Segmentation

This project performs customer segmentation for a retail store using **Machine Learning** techniques such as **K-Means Clustering** and **Principal Component Analysis (PCA)** to group customers based on purchasing behavior and demographics.

## Project Objective

The main objective is to divide customers into different groups so businesses can understand customer behavior and create targeted marketing strategies.

## Technologies Used

- Python  
- Pandas  
- NumPy  
- Matplotlib  
- Seaborn  
- Scikit-learn  
- Plotly  
- Jupyter Notebook / Google Colab  

## Dataset

Dataset used: **Mall_Customers.csv**

Features:

- CustomerID  
- Gender  
- Age  
- Annual Income (k$)  
- Spending Score (1-100)  

## Workflow

1. Data Preprocessing  
   - One-Hot Encoding  
   - Standard Scaling  

2. PCA  
   - Reduce dimensions for clustering  

3. K-Means Clustering  
   - Customer grouping based on similarity  

4. Elbow Method  
   - Find optimal number of clusters  

5. Model Evaluation  
   - Silhouette Score Analysis  

6. Visualization  
   - Cluster plots  
   - Customer distribution graphs  
   - Radar chart for customer personas  

## Results

- Created **5 customer segments**  
- Identified high-value and budget-conscious customers  
- Improved understanding of customer purchasing patterns  

## Project Structure

```text
Retail_Customer_Segmentation/
│── Task2.ipynb
│── Mall_Customers.csv
│── README.md
```

## How to Run

```bash
pip install pandas numpy matplotlib seaborn scikit-learn plotly
jupyter notebook
```

## Author

AADARSH NANNA  
B.Tech Artificial Intelligence & Data Science
