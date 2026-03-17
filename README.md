# INX Future Inc. - Employee Performance Analysis 📊

## 🏢 Project Overview
INX Future Inc. is a leading data analytics and automation solutions provider. Recently, the company has faced a decline in employee performance, leading to service delivery escalations. The CEO, Mr. Brain, initiated this data science project to uncover the core underlying causes of this performance drop and to build a predictive model to assist HR in future hiring—all without penalizing current employees or damaging company morale.

## 🎯 Objectives
1. Analyze department-wise performance to identify areas of concern.
2. Discover the Top 3 factors directly affecting employee performance.
3. Train a Machine Learning model capable of predicting employee performance based on specific inputs.
4. Provide data-driven, actionable recommendations for top management.

## 📁 Repository Structure
This project strictly adheres to a professional data science directory structure:

```text
├── Project Summary/       <- Executive summaries, analysis methodology, and recommendations
├── data/                  
│   ├── processed/         <- Cleaned and encoded data ready for modeling
│   └── raw/               <- Original, immutable data dump
├── references/            <- Data dictionaries and explanatory materials
├── src/                   <- Source code for the project
│   ├── Data Processing/   <- Data cleaning and Exploratory Data Analysis (EDA) notebooks
│   ├── models/            <- Machine learning training and prediction notebooks
│   └── visualization/     <- Advanced exploratory visualizations
├── .gitignore             <- Specifies intentionally untracked files to ignore
├── requirements.txt       <- Project dependencies for environment reproducibility
└── README.md              <- The top-level README for developers using this project
```

## 🧠 Key Insights
Through rigorous Exploratory Data Analysis (EDA), the following insights were uncovered:
* **Departmental Discrepancies:** The **Sales** department currently holds the highest number of low-performing employees, while **Development** and **R&D** harbor the highest concentration of top performers.
* **Top 3 Performance Factors:** Pearson correlation analysis revealed that performance is most heavily influenced by:
  1. `EmpEnvironmentSatisfaction`
  2. `EmpLastSalaryHikePercent`
  3. `YearsSinceLastPromotion`

## 🤖 Machine Learning Model
A **Random Forest Classifier** was trained to predict the `PerformanceRating` (Classes: 2, 3, 4) of employees. 
* **Preprocessing:** Features were encoded using `LabelEncoder` and normalized using `StandardScaler`.
* **Performance:** The model achieved an outstanding **Overall Accuracy of 93.75%** on unseen test data, making it highly viable for HR to use during the hiring pipeline.

## 🚀 How to Run the Project
To reproduce this project locally, follow these steps:

1. **Clone the repository:**
   ```bash
   git clone https://github.com/your-username/INX-Employee-Performance.git
   cd INX-Employee-Performance
   ```
2. **Create a virtual environment and install dependencies:**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows use `venv\Scripts\activate`
   pip install -r requirements.txt
   ```
3. **Launch Jupyter Notebook:**
   ```bash
   jupyter notebook
   ```
4. **Execute the notebooks in order:**
   * `src/Data Processing/data_processing.ipynb`
   * `src/Data Processing/data_exploratory_analysis.ipynb`
   * `src/models/train_model.ipynb`