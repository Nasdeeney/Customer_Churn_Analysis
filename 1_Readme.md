# Customer Churn Data Cleaning & Analysis

This project demonstrates how to clean and prepare a customer churn dataset for analysis.

## Steps Performed

1. **Import Libraries**  
   - Used `pandas` for data manipulation, `matplotlib` & `seaborn` for visualization.  

2. **Load Data**  
   - Loaded the dataset from `customer_churn_prediction_dataset.csv`.  

3. **Data Cleaning**  
   - Removed duplicates and missing values.  
   - Converted `TotalCharges` to numeric (invalid entries handled).  
   - Dropped rows with missing `TotalCharges`.  

4. **Feature Engineering**  
   - Created `MonthlyRevenue = MonthlyCharges * tenure`.  
   - Added `ChurnFlag` column (1 = Yes, 0 = No).  

5. **Analysis**  
   - Average monthly charges by **Contract type**.  
   - Total revenue by **Payment Method**.  
   - Standard deviation of **Tenure** by Internet Service.  
   - Maximum revenue per **Customer**.  

6. **Visualizations**  
   - Distribution of Monthly Charges.  
   - Churn rate over Tenure.  

7. **Output**  
   - Cleaned dataset saved as `cleaned_customer_churn_data.csv`.  

## Requirements
- Python 3.x  
- pandas  
- matplotlib  
- seaborn  

Install dependencies with:  
```bash
pip install pandas matplotlib seaborn
