# Healthcare Data Analysis & Modeling | Exploratory Data Analysis (EDA)





📌 Project Overview

This repository presents an end-to-end Exploratory Data Analysis (EDA) and Predictive Modeling workflow on healthcare records using Python. The project focuses on transforming raw Excel healthcare data into structured insights through statistical exploration, visual storytelling, and serialized machine learning pipelines (Pickle) for reproducible inference.

🎯 Project Objectives

• Data Inspection & Cleaning: Detect and resolve missing values, duplicate entries, and inconsistent data types across patient/clinical records.
• Exploratory Data Analysis (EDA): Examine univariate distributions, bivariate relationships, and multi-feature correlations.
• Data Visualization: Build clear, publication-ready charts using Matplotlib and Seaborn to highlight demographic and clinical patterns.
• Predictive Modeling & Serialization: Train a machine learning model in healthcare_model.py and export both the processed dataset (healthcare_data.pkl) and trained model (Healthcare.pkl) for rapid reuse.

🛠 Technologies & Libraries Used

• Programming Language: Python 3
• Interactive Environment: Jupyter Notebook
• Data Manipulation & Analysis: Pandas, NumPy
• Data Visualization: Matplotlib, Seaborn
• Machine Learning & Preprocessing: Scikit-Learn (update if using XGBoost/Statsmodels)
• Artifact Serialization: Pickle

## 📂 Repository Structure

EDA-_project-on-HEALTHCARE/ ---
- healthcare_dataset.xls    ---   # Raw healthcare dataset in Excel format
- healthcare.ipynb         ---   # Main notebook for data cleaning, EDA, and visualizations
- healthcare_model.py        ---  # Python script for preprocessing, model training, and evaluation
- loading_from_pickle.ipynb ---   # Notebook demonstrating artifact loading and inference using .pkl files
- Healthcare.pkl             --- # Serialized trained model artifact
- healthcare_data.pkl        --- # Serialized cleaned/preprocessed dataset
- README.md                   ---- # Comprehensive project documentation
Use code with caution.

📊 Dataset Description

• Source File: healthcare_dataset.xls
• Dimensions: [55500] records × [15] features
• Target Variable:  [Insert Target Column Name, e.g., Test Results / Medical Condition / Readmission]
• Key Feature Categories:
	• Demographics: [e.g., Age, Gender, Blood Type]
	• Clinical & Admission Details: [e.g., Medical Condition, Admission Type, Hospital, Medication]
	• Financial / Billing: [e.g., Billing Amount, Insurance Provider]

🔍 End-to-End Project Workflow


1. Data Loading & Initial Inspection

• Loaded healthcare_dataset.xls into a Pandas DataFrame.
• Inspected dataset shape, column data types, memory usage, and summary statistics (.info(), .describe()).

2. Data Cleaning & Preprocessing

• Audited null/missing values and applied appropriate imputation or removal strategies.
• Identified and dropped duplicate records to prevent data leakage or skewed distributions.
• Standardized categorical labels and converted date/numerical fields into analysis-ready formats.

3. Exploratory Data Analysis & Visualization (healthcare.ipynb)

• Univariate Analysis: Evaluated distributions of continuous variables (histograms, boxplots) and category frequencies (count plots).
• Bivariate & Multivariate Analysis: Investigated relationships between patient demographics, clinical conditions, and target outcomes using grouped aggregations and correlation heatmaps.
• Outlier Detection: Checked numerical ranges for anomalies before modeling.

4. Modeling & Serialization (healthcare_model.py & loading_from_pickle.ipynb)

• Encoded categorical features and split data into training and testing sets.
• Trained [Insert Model Name, e.g., Random Forest / Logistic Regression] to predict [Insert Target].
• Exported the cleaned DataFrame to healthcare_data.pkl and the trained estimator to Healthcare.pkl.
• Verified artifact portability in loading_from_pickle.ipynb by reloading .pkl files and generating predictions without re-running raw preprocessing.



▶️ How to Run This Project


1. Clone the Repository

bash
git clone https://github.com/Rajashri2317/EDA-_project-on-HEALTHCARE.git
cd EDA-_project-on-HEALTHCARE
Use code with caution.

2. Install Dependencies

bash
pip install pandas numpy matplotlib seaborn xlrd openpyxl scikit-learn jupyter
Use code with caution.

3. Explore the Analysis & Run the Model

• View Full EDA & Visuals:bash
jupyter notebook healthcare.ipynb
Use code with caution.
• Train & Export Model Artifacts:bash
python healthcare_model.py
Use code with caution.
• Test Saved Pickle Artifacts:bash
jupyter notebook loading_from_pickle.ipynb
Use code with caution.

💡 Key Learning Outcomes

• Executing structured data cleaning and preprocessing on real-world Excel datasets.
• Designing informative statistical visualizations with Matplotlib and Seaborn.
• Modularizing data science workflows by separating exploratory notebooks (healthcare.ipynb) from production training scripts (healthcare_model.py).
• Implementing model and data serialization using Python's pickle module.

👩‍💻 Author

Rajashri Durgannavar
• GitHub: @Rajashri2317
⭐ If you find this project helpful or interesting, feel free to star the repository!




