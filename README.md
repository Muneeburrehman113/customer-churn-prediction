# Customer Churn Prediction  

## 📌 Project Overview  
This project focuses on predicting **telecom customer churn** using machine learning techniques. The goal is to identify customers who are most likely to leave the service and uncover the key factors contributing to churn.  

## 🛠 Steps Followed  
1. **Data Loading & Cleaning** – Handled missing values, converted data types, and prepared the dataset.  
2. **Exploratory Data Analysis (EDA)** – Analyzed customer patterns, visualized churn distribution, and explored correlations.  
3. **Feature Engineering** – Encoded categorical variables and scaled numerical features.  
4. **Model Training & Evaluation** – Trained multiple models (Logistic Regression, Random Forest, etc.) and evaluated using accuracy, precision, recall, and F1-score.  
5. **Insights Extraction** – Identified key drivers of churn for business decision-making.  

## 🔍 Key Insights  
- **Higher TotalCharges & MonthlyCharges** → Customers are more likely to churn.  
- **Lower Tenure** → Short-term customers have a higher churn rate.  
- Improving these factors can help reduce churn significantly.  

## 📂 Files in this Repository  
- `Customer_Churn_Prediction.ipynb` – Jupyter Notebook with full analysis and model building.  
- `customer_churn_data.csv` – Dataset used in the project.  
- `churn_predictions.csv` – Model predictions for each customer.  

## 📊 Technologies Used  
- Python (Pandas, NumPy, Scikit-learn, Matplotlib, Seaborn)  
- Jupyter Notebook  

## 🚀 How to Run  
1. Clone this repository:  
   ```bash
   git clone https://github.com/yourusername/customer-churn-prediction.git
   ```
2. Install required dependencies:  
   ```bash
   pip install -r requirements.txt
   ```
3. Open the notebook and run all cells.  

## 📜 License  
This project is open-source under the [MIT License](LICENSE).  
