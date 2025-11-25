# Banking Transactions Clustering Analysis

## 📌 Project Overview
This project analyzes banking transaction data to segment customers into distinct groups using clustering techniques. The dataset contains over 1 million transactions with customer demographics and transaction details.

## 🎯 Objectives
- Perform comprehensive data cleaning and preprocessing
- Identify customer segments using K-Means clustering
- Analyze cluster characteristics to understand different customer behaviors
- Visualize clustering results for business insights

## 📊 Dataset Information
The dataset contains the following features:
- **TransactionID**: Unique identifier for each transaction
- **CustomerID**: Unique identifier for each customer
- **CustomerDOB**: Customer date of birth
- **CustGender**: Customer gender (M/F)
- **CustLocation**: Customer location/city
- **CustAccountBalance**: Customer account balance
- **TransactionDate**: Date of transaction
- **TransactionTime**: Time of transaction
- **TransactionAmount (INR)**: Transaction amount in Indian Rupees

## 🔧 Data Preprocessing Steps
1. **Data Loading & Exploration**: Initial analysis of dataset structure and statistics
2. **Missing Value Handling**: Removed rows with missing values
3. **Data Type Conversion**: Converted date columns to datetime format
4. **Age Calculation**: Derived customer age from date of birth
5. **Outlier Treatment**: Removed unrealistic age values and filtered valid date ranges
6. **Data Scaling**: Standardized numerical features for clustering
7. **Data Sampling**: Used 100,000 records for computational efficiency

## 🧮 Clustering Methodology
- **Algorithm**: K-Means Clustering
- **Optimal Clusters**: Determined using the Elbow Method (k=5)
- **Features Used**: 
  - CustGender (encoded)
  - CustAccountBalance
  - TransactionTime
  - TransactionAmount
  - Age

## 📈 Results
- **5 distinct customer segments** identified
- **Cluster analysis** reveals different spending patterns and demographic characteristics
- **Visualizations** include scatter plots and radar charts to compare cluster profiles

## 🛠️ Technologies Used
- Python 3.12.7
- Pandas & NumPy (Data manipulation)
- Scikit-learn (Machine Learning)
- Matplotlib & Seaborn (Visualization)

## 📁 File Structure
