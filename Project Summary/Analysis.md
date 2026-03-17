# Data Analysis & Methodology

## 1. Feature Engineering & Selection
* **Data Processing:** The dataset contained no missing values. The `EmpNumber` column was set as the index as it acts purely as an identifier and holds no predictive variance.
* **Feature Transformations:** Categorical text features (e.g., Department, Gender, Job Role) were numerically transformed using `LabelEncoder`.
* **Feature Scaling:** `StandardScaler` was applied to normalize the numerical features, ensuring that features with larger scales did not disproportionately influence the model.

## 2. Correlation & Important Features
A Pearson correlation matrix was computed against the target variable, `PerformanceRating`. The top 3 features with the highest absolute correlation were selected:
1. **EmpEnvironmentSatisfaction**
2. **EmpLastSalaryHikePercent**
3. **YearsSinceLastPromotion**

## 3. Algorithm & Training Method
* **Algorithm Chosen:** `RandomForestClassifier`. This ensemble learning method was chosen because it handles non-linear relationships well, prevents overfitting, and is highly effective for multi-class classification problems.
* **Training Setup:** The data was split into 80% training and 20% testing sets. We utilized `stratify=y` to ensure the proportional distribution of the performance ratings (2, 3, and 4) across both sets.
* **Techniques & Tools:** Python, Pandas (Data Manipulation), Seaborn/Matplotlib (EDA Visualizations), and Scikit-Learn (Modeling and Preprocessing).