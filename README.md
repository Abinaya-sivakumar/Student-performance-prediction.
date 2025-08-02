# Student-performance-prediction.
📌 Project Goal
To analyze student academic performance and predict whether a student will pass or fail based on various factors such as study time, family background, absences, and more.
📊 Dataset Used
Source: UCI Machine Learning Repository – Student Performance Data Set
Attributes: Includes demographics, study habits, family information, and academic history.
Target: Result – Pass or Fail (derived based on grades)
🛠️ Tools & Libraries
pandas – Data cleaning and manipulation
seaborn – Data visualization
matplotlib – Plotting and visual insights
scikit-learn – Machine Learning models (train/test split, accuracy, precision, recall)
🔍 Project Steps
Data Preprocessing
Loaded dataset
Handled missing values
Feature engineering (converted grades to 'Pass'/'Fail')
Exploratory Data Analysis (EDA)
Visualized distribution of key features
Examined correlation between features and results
Model Building
Applied classification models (e.g., Logistic Regression, Decision Tree)
Evaluated with accuracy, precision, and recall
Model Evaluation
Identified most predictive features
Reported model performance
✅ Results & Insights
Most predictive features: Study time, failures, absences, parental education
Achieved ~X% accuracy (replace with your actual accuracy)
Balanced precision and recall indicate fair model performance
Visualizations helped uncover key performance patterns among students

├── student_performance.ipynb   # Main analysis notebook
├── dataset.csv                 # Raw dataset (or link)
├── README.md                   # Project summary
