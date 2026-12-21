🚀 Customer Churn Prediction & Cost Analysis

A Machine Learning project focused on analyzing customer churn patterns and predicting customers who are likely to leave a company's services. This project uses Exploratory Data Analysis (EDA), feature engineering, multiple classification algorithms, and hyperparameter tuning to develop a predictive churn model.

🎯 1. Business Objective

Customer churn is one of the major challenges businesses face, particularly subscription-based and service-oriented companies. When customers discontinue their services, businesses may experience revenue loss, reduced customer retention, and increased customer acquisition costs.

The primary objective of this project is to develop a Machine Learning solution that helps businesses identify customers who are more likely to churn by analyzing their historical customer data.

The project aims to:

- Analyze customer behavior and identify patterns associated with churn.
- Understand the relationship between customer tenure, monthly charges, and churn.
- Develop predictive models to classify customers as likely to churn or stay.
- Identify potentially high-risk customers to support customer retention strategies.
- Build a reusable prediction model that can be integrated into a Streamlit application.

💼 2. Business Problem

Businesses often struggle to identify customers who are at risk of leaving their services. Without predictive insights, retention teams may rely on general marketing campaigns instead of focusing on customers who are more likely to discontinue their services.

This project addresses this problem by developing a customer churn prediction model that can help businesses identify potentially at-risk customers before they leave.

By using these predictions, businesses can potentially:

- Prioritize customers who may require additional attention.
- Investigate customer dissatisfaction and service-related issues.
- Develop targeted customer retention strategies.
- Make more informed, data-driven business decisions.

Note: This project focuses on churn prediction and analysis. A complete financial cost-benefit analysis would require additional information such as customer lifetime value, retention campaign costs, and intervention outcomes.

📊 3. Dataset Overview

The project uses a customer churn dataset containing 1,000 customer records and 10 columns.

The dataset includes the following features:

Column| Description
CustomerID| Unique customer identifier
Age| Customer age
Gender| Customer gender
Tenure| Duration of the customer relationship
MonthlyCharges| Monthly amount charged to customers
ContractType| Type of customer contract
InternetService| Internet service information
TotalCharges| Total amount charged to customers
TechSupport| Technical support information
Churn| Indicates whether a customer has left the service

🔍 4. Exploratory Data Analysis (EDA)

Exploratory Data Analysis was performed to understand customer behavior, identify patterns, and investigate relationships between different variables.

The analysis included:

- Understanding dataset structure and statistical summaries.
- Checking missing values and duplicate records.
- Analyzing customer churn distribution.
- Comparing average monthly charges between churned and retained customers.
- Analyzing customer tenure and its relationship with churn.
- Exploring monthly charges across different contract types.
- Visualizing feature distributions and correlations.

📌 Key Business Insights

The analysis revealed the following differences between churned and retained customers:

Metric| Retained Customers| Churned Customers
Average Monthly Charges| 62.55| 75.96
Average Tenure| 30.26| 17.48
Average Age| 43.49| 44.83

Key observations:

- Customers who churned had higher average monthly charges.
- Churned customers had significantly shorter average tenure.
- These patterns suggest that pricing and customer relationship duration may be useful factors to investigate when developing customer retention strategies.

These findings represent descriptive patterns in the dataset and do not establish causation.

🛠️ 5. Data Preprocessing & Feature Engineering

Before training Machine Learning models, the dataset was prepared through several preprocessing steps.

The following operations were performed:

- Handled missing values in the "InternetService" column.
- Checked and verified duplicate records.
- Converted categorical variables into numerical representations.
- Encoded the target variable "Churn" into binary values.
- Selected relevant features for model training.
- Divided the dataset into training and testing sets using an 80/20 split.
- Applied StandardScaler for feature scaling.

Selected Features

The following four features were selected for model training:

- Age
- Gender
- Tenure
- MonthlyCharges

Target Variable: Churn

🤖 6. Machine Learning Models

Multiple Machine Learning classification algorithms were implemented and explored to develop a customer churn prediction model.

The following algorithms were used:

Algorithm| Purpose
Logistic Regression| Baseline classification
K-Nearest Neighbors (KNN)| Distance-based classification
Support Vector Machine (SVM)| Classification using an optimal decision boundary
Decision Tree| Rule-based classification
Random Forest| Ensemble-based classification

⚙️ Hyperparameter Tuning

To improve model selection and explore different parameter combinations, GridSearchCV was implemented with 5-fold cross-validation.

Hyperparameter tuning was performed for:

- K-Nearest Neighbors
- Support Vector Machine
- Decision Tree
- Random Forest

The best estimator from the SVM GridSearchCV process was selected as the final model.

Selected SVM Parameters:

- C: 0.01
- Kernel: Linear

📈 7. Model Evaluation

The notebook includes an accuracy-based evaluation approach.

However, the evaluation workflow requires further correction before reliable performance claims can be made.

Areas requiring improvement include:

- Applying the training-fitted scaler to test data using "transform()" rather than fitting a new scaler on the test set.
- Ensuring all models are evaluated on the same unseen test dataset.
- Correcting prediction references in the Decision Tree evaluation.
- Fixing the accuracy evaluation function.

For a more comprehensive evaluation, the following metrics should be included:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix
- ROC-AUC

For customer churn prediction, precision and recall are particularly important because businesses need to understand both incorrectly flagged customers and customers who churn but were not identified by the model.

💾 8. Model Saving & Deployment

After model selection, the trained SVM model and feature scaler were saved using Joblib.

The following artifacts were created:

File| Description
model.pkl| Saved trained SVM model
scaler.pkl| Saved StandardScaler object

These files are intended to be reused in a Streamlit application for customer churn predictions.

The Streamlit application can load the saved model and scaler, process customer inputs, and generate predictions.

🧰 9. Tools & Technologies

The following tools and technologies were used throughout the project:

Technology| Purpose
Python| Programming language
Pandas| Data manipulation and analysis
NumPy| Numerical computations
Matplotlib| Data visualization
Seaborn| Statistical visualization
Scikit-learn| Machine Learning algorithms and preprocessing
GridSearchCV| Hyperparameter tuning
Joblib| Model and scaler serialization
Jupyter Notebook| Development and experimentation
Streamlit| Web application integration

🔄 10. Project Workflow

The project follows this workflow:

1. Data Collection and Loading
2. Data Inspection and Understanding
3. Data Cleaning and Preprocessing
4. Exploratory Data Analysis (EDA)
5. Feature Selection and Engineering
6. Train-Test Split
7. Feature Scaling
8. Machine Learning Model Development
9. Hyperparameter Tuning
10. Model Selection
11. Model and Scaler Serialization
12. Streamlit Application Integration

📁 11. Project Structure

Customer-Churn-Prediction/
│
├── Churn Prediction cost project.ipynb
├── app.py
├── model.pkl
├── scaler.pkl
├── customer_churn_data.csv
├── requirements.txt
└── README.md

⚙️ 12. Installation & Usage

Step 1: Clone the Repository

git clone <your-repository-url>

Step 2: Navigate to the Project Directory

cd Customer-Churn-Prediction

Step 3: Install Dependencies

pip install -r requirements.txt

Alternatively, install the main libraries manually:

pip install pandas numpy matplotlib seaborn scikit-learn joblib jupyter streamlit

Step 4: Run the Jupyter Notebook

jupyter notebook

Open the project notebook and execute the cells to explore the analysis and model development process.

Step 5: Run the Streamlit Application

streamlit run app.py

Make sure the saved model and scaler files are available in the expected directory.

💡 13. Business Value

The developed churn prediction approach can support businesses in making more informed customer retention decisions.

Potential business applications include:

- Identifying customers who may be at risk of leaving.
- Helping retention teams prioritize customer follow-ups.
- Investigating pricing-related churn patterns.
- Understanding customer behavior through data analysis.
- Supporting targeted customer retention initiatives.

By combining data analysis with predictive modeling, businesses can move toward a more proactive and data-driven approach to customer retention.

🔮 14. Future Improvements

Several improvements can make this project more reliable and valuable for real-world business applications:

- Improve model evaluation using appropriate classification metrics.
- Explore additional customer features such as ContractType, TotalCharges, InternetService, and TechSupport.
- Investigate class imbalance if present.
- Implement a complete Scikit-learn preprocessing and prediction pipeline.
- Add model explainability to understand the factors influencing churn predictions.
- Integrate churn probability and risk categorization into the Streamlit application.
- Perform financial cost-benefit analysis using actual business data.
- Monitor model performance with new customer data.

🏁 15. Conclusion

This project demonstrates how Machine Learning can be applied to customer churn analysis and prediction.

Through data preprocessing, exploratory data analysis, feature selection, multiple classification algorithms, and hyperparameter tuning, a Support Vector Machine model was selected and saved for further application integration.

The overall goal is to demonstrate how historical customer data can be transformed into predictive insights that support customer retention strategies and data-driven business decisions.

---

🚀 Developed as a Customer Churn Prediction & Cost Analysis Machine Learning Project.

