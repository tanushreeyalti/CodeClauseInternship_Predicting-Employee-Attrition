**Predicting Employee Attrition**
This project predicts whether an employee is likely to leave a company using various machine learning algorithms.
It analyzes employee attributes such as age, salary, job satisfaction, years at the company, and more to determine attrition risk.

📌 **Dataset**
Source: IBM HR Analytics Employee Attrition Dataset – Kaggle

Format: CSV file containing employee details with target labels:

Yes = Employee will leave

No = Employee will stay

🚀 **Technologies Used
Python (Jupyter Notebook)**

**Libraries:**

pandas, numpy → Data handling

matplotlib, seaborn → Data visualization

scikit-learn → Machine learning models and evaluation

🧠 **Machine Learning Models Implemented
Logistic Regression**

Decision Tree Classifier

Random Forest Classifier

K-Nearest Neighbors (KNN)

📊**Visualizations**
Correlation heatmap

Feature importance plots

Confusion matrix

ROC curves

📂 **Project Structure**
bash
Copy
Edit
Employee-Attrition-Prediction/
│── employee_attrition.csv    # Dataset
│── attrition_analysis.ipynb  # Jupyter Notebook with code
│── README.md                 # Documentation
│── images/                   # Visualization outputs
📈 **Model Performance Example**
Model	Accuracy
Logistic Regression	84%
Decision Tree	79%
Random Forest	88%
KNN	82%

⚡ **How to Run**
Clone this repository:

bash
Copy
Edit
git clone https://github.com/yourusername/Employee-Attrition-Prediction.git
Install required dependencies:

bash
Copy
Edit
pip install -r requirements.txt
Open Jupyter Notebook:

bash
Copy
Edit
jupyter notebook attrition_analysis.ipynb
