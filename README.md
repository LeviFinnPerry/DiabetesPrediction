# Diabetes Prediction

Diabetes is a common condition leading to worse health outcomes and higher costs on medical providers. Based on prior health records, hospitals and medical providers can benefit from individual patients being flagged for diabetes risk based on known correlations in health metrics.

*Can diabetes be accurately predicted through electronic health records?*
In this case not entirely, with an positive recall around 63%. The Decision Tree's non-diabetes recall rounds to 100%, indentifying nearly all actual negative cases.

### Baseline:

91.5% of the individuals in the dataset do not have diabetes. Therefore the baseline if the model predicts all individuals do not have diabetes would be 91.2% accurate.

## Dataset

The dataset is from [Kaggle](https://www.kaggle.com/datasets/iammustafatz/diabetes-prediction-dataset/), with 100,000 rows.

| Features | Description | Values/Range |
|----|----|----|
| gender | Biological sex | male, female, other |
| age | Age of the individual | 0-80 |
| hypertension | Whether blood pressure is persistently elevated | 0: No hypertension, 1: Hypertension |
| heart_disease | Whether the individual has a type of heart disease | 0: No heart disease, 1: Heart disease |
| smoking_history | Whether the individual is currently or has a history of smoking | Never, not current, former, current, ever, no info |
| bmi | Body mass index | 10-95.7 |
| HbA1c_level | Hemoglobin A1c. Measure of average blood sugar levels | 3.5-9 |
| blood_glucose_level | Amount of blood glucose in the bloodstream | 80-300 |
| diabetes | Target variable. Whether the individual has diabetes. | 0: No diabetes, 1: Diabetes |

Note: smoking_history was not used given the confusing classifications such as `ever` to describe both former or current smokers, with 36% having `no info`.

## Steps:

### Data Cleaning:

The data contained no missing values, however there were duplicates. 36% of individuals has `no info` as Smoking history so this column was removed and children under 2 years of age were broken down by month. As none of these individuals has diabetes this was rounded down to the closest year of age.

### Exploratory Data Analysis:
Explored feature distributions and relationships using histograms, boxplots and a correlation matrix. Blood glucose and HbA1c levels are the strongest predictors, with age and BMI also showing meaningful positive relationships with diabetes. Hypertension and heart disease were weakly associated, while gender showed negligable relationship.

### Feature Engineering:
BMI, HbA1c and blood glucose were grouped into categories matching health guidelines, the one-hot encoded along with gender. BMI and blood glucose were also transformed with `log1p` to compress their ranges (without negative values) and reduce the influence of high values; replacing the original continuous columns. 

### Model Training:
The data was split into training and test sets using a stratified 80/20 split. Logistic Regression and K-Nearest Neighbours was trained using scaled features, while the Decision Tree did not require scaling. All three models are evaluated on the same test set.

### Evaluation:
The Decision Tree performed best overall, with 96.7% accuracy and a positive class F1 score of 0.77. It correctly identified nearly all non-diabetes cases, while its recall for diabetes cases was 63%. KNN had slightly higher diabetes recall at 65%, and Logistic regression has 95.8% accuracy.
