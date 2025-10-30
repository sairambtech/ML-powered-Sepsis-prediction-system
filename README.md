🧠 ML-Powered Sepsis Prediction System

📘 Overview

This project demonstrates a complete machine learning workflow for predicting sepsis risk based on patient physiological parameters and lab test values.
It aims to help in early detection of sepsis, improving clinical decision-making and patient outcomes.

⸻

🎯 Objectives
	•	Build and evaluate a predictive model to classify patients at risk of sepsis.
	•	Handle missing data, outliers, and imbalanced classes efficiently.
	•	Compare multiple machine learning models and identify the best-performing one.
	•	Provide an interactive prediction interface for user input.

⸻

⚙️ Workflow
	1.	Data Generation / Collection:
	•	Used or simulated dataset containing patient vitals and lab measurements.
	•	Introduced controlled missing values and outliers to mimic real-world data.
	2.	Data Preprocessing:
	•	Handled missing data using median imputation.
	•	Removed outliers using IQR clipping.
	•	Balanced data using SMOTE (Synthetic Minority Over-sampling Technique).
	•	Scaled features for model consistency.
	3.	Model Training & Evaluation:
	•	Trained multiple models including:
	•	Logistic Regression
	•	Random Forest
	•	Gradient Boosting
	•	Support Vector Machine (SVM)
	•	Evaluated using AUC, accuracy, precision, recall, and F1-score.
	•	Selected the best-performing model based on AUC.
	4.	Visualization:
	•	Feature correlation heatmap
	•	ROC curves for all models
	•	Confusion matrix for best model
	•	Class distribution before and after SMOTE
	•	Feature importance visualization
	5.	Model Saving & Deployment:
	•	Saved best model along with preprocessing objects (imputer and scaler).
	•	Developed an interactive prediction interface using ipywidgets or Streamlit.
	•	Environment setup for potential deployment using Streamlit + ngrok.

⸻

🧩 Technologies Used
	•	Programming Language: Python
	•	Libraries: NumPy, Pandas, Scikit-learn, Matplotlib, Seaborn, Imbalanced-learn (SMOTE)
	•	Platform: Google Colab / Jupyter Notebook
	•	Visualization: Matplotlib, Seaborn
	•	Deployment: Streamlit, ngrok

⸻

📊 Results
	•	Compared multiple models and identified the best-performing one (based on AUC).
	•	Visualized performance metrics to interpret model reliability and feature importance.
	•	Demonstrated an end-to-end ML pipeline ready for real-world data deployment.

⸻

🚀 Future Scope
	•	Integrate live patient data through APIs.
	•	Deploy as a web-based health monitoring application using Streamlit.
	•	Optimize models using hyperparameter tuning and ensemble methods.

