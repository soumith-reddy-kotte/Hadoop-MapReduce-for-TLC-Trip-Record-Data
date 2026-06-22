# Lead Scoring Using Logistic Regression

Lead scoring is a widely used business application of logistic regression, where the model predicts the probability of a lead converting into a customer. This enables organizations to prioritize high-potential leads and improve sales efficiency.

## Problem Statement

X Education, an online education provider, offers professional courses to working individuals. The company generates leads from multiple channels, including:

* Company website
* Customer referrals
* Search engines such as Google
* Social media platforms such as Facebook and YouTube
* Various online marketing campaigns

Currently, only about 38% of the generated leads are converted into paying customers.

## Business Objectives

The primary objectives of this project are:

* Identify leads with the highest likelihood of conversion.
* Assign a lead score between 0 and 100 to each lead, where higher scores indicate a greater probability of conversion.
* Support business-specific requirements, including:

  * Maximizing identification of potential leads during periods when additional resources (such as interns) are available.
  * Reducing unnecessary follow-up calls when quarterly sales targets have already been achieved.

---

# Lead Scoring Modeling Process

The goal of the model is to estimate conversion probability and assign a corresponding lead score. The project was completed through the following stages:

## 1. Exploratory Data Analysis (EDA)

### Data Cleaning – Missing Value Treatment

* Six variables, including all Asymmetrique score/index attributes and Lead Profile/Quality fields, contained more than 40% missing values and were excluded from modeling.
* The `City` and `Country` columns were removed due to excessive missing values and limited category variation.
* Categories within `Specialization`, `Tags`, and `What is your current occupation` were restructured based on their distributions and predictive importance.
* Missing values were handled as follows:

  * `Specialization` → Assigned as "Unknown"
  * `Tags` → Merged into a consolidated category
  * `What is your current occupation` → Distributed proportionally across existing categories
* Mean and mode imputation techniques were applied to variables with low levels of missing data.

### Data Understanding and Transformation

* Both `Last Activity` and `Last Notable Activity` represented similar information.
* `Last Notable Activity` was retained as it provided more meaningful behavioral insights and was considered a stronger predictor of conversion.

### Univariate Analysis

#### Binary Variables

* Removed variables where a single category accounted for more than 99% of observations.

#### Categorical Variables

* Consolidated low-frequency categories in:

  * `Lead Source`
  * `Last Notable Activity`

#### Numerical Variables

* Treated outliers in:

  * `TotalVisits`
  * `Page Views Per Visit`

### Multivariate Analysis

* Removed `TotalVisits` due to its strong correlation with `Page Views Per Visit`.

---

## 2. Data Preparation

The following preprocessing steps were performed:

* Converted categorical variables into dummy variables.
* Removed redundant dummy columns to avoid multicollinearity.
* Set `Lead Number` as the dataset index and removed it as a feature.
* Split the dataset into training and testing sets using a 70:30 ratio.
* Standardized numerical variables using StandardScaler.
* Performed correlation analysis and removed variables exhibiting correlations greater than 70%.

---

## 3. Model Development

* The final cleaned dataset contained 19 predictor variables.
* An initial logistic regression model was built using the `statsmodels` library.
* Variables with high p-values were iteratively removed.
* Recursive Feature Elimination (RFE) was used to identify the most relevant features.
* The final model included 11 significant variables, all satisfying:

  * p-value < 0.05
  * Acceptable Variance Inflation Factor (VIF) levels
* The ROC-AUC score achieved was approximately 0.95, indicating excellent model performance.

---

## 4. Model Evaluation

The model was evaluated using multiple performance metrics across both training and test datasets.

### Performance Summary

| Metric      | Train (Cut-off 0.27) | Train (Cut-off 0.36) | Test   |
| ----------- | -------------------- | -------------------- | ------ |
| Accuracy    | 88.93%               | 89.72%               | 90.04% |
| Sensitivity | 88.44%               | 86.54%               | 86.67% |
| Specificity | 89.23%               | 91.68%               | 92.25% |
| Precision   | 83.50%               | 86.50%               | 87.95% |
| Recall      | 88.44%               | 86.54%               | 86.67% |

The ROC curve demonstrated strong classification performance with an AUC of approximately 0.95.

---

# Key Factors Influencing Lead Conversion

The following variables were identified as the strongest predictors of lead conversion:

* Tags_Conversion_Chances_HIGH_CONVERSION_CHANCES
* Last_Notable_Activity_SMS_Sent
* Lead_Source_Direct_Traffic
* Lead_Source_Organic_Search
* Lead_Origin_Lead_Import
* Lead_Source_Google
* Lead_Source_Reference
* Lead_Source_Olark_Chat
* Total_Time_Spent_on_Website
* Last_Notable_Activity_Email_Opened
* Lead_Origin_Landing_Page_Submission

---

# Threshold Selection: Precision vs Recall

Two probability cut-off values were evaluated:

| Accuracy, Sensitivity & Specificity Focus | Precision & Recall Focus |
| ----------------------------------------- | ------------------------ |
| Cut-off = 0.27                            | Cut-off = 0.36           |

After comparing both approaches, a cut-off value of **0.36** was selected as the final threshold for classifying leads as converted or non-converted. This threshold provided a balanced trade-off between precision and recall while maintaining strong overall model performance.

---

# Recommendations

## Improving Focus on High-Conversion Leads

To reduce unnecessary sales calls and improve operational efficiency, the following strategies are recommended:

### Model Optimization

* Increase the probability threshold to improve precision and focus on the most promising leads.
* Retrain the model regularly using updated lead data to maintain predictive accuracy.
* Explore alternative machine learning algorithms and compare their performance against logistic regression.

### Business Process Improvements

* Prioritize leads already tagged with high conversion potential.
* Use automated communication channels such as SMS and email campaigns for lead nurturing.
* Enhance website engagement through chatbots and guided questionnaires to collect richer lead information.
* Focus sales efforts on leads with higher lead scores throughout the customer acquisition process.

Whenever direct phone outreach is required, prioritize leads with the highest predicted lead scores.

# Important Links

* [Python Code](./Lead_Scoring_Case_Study_Final.ipynb)
* [Project Presentation](./Lead_Scoring_Case_Study_Presentation_Final.pdf)
* [Subjective Questions and Answers](./Lead_Scoring_Subjective_Questions_Response_Final.pdf)
* [Project Summary](./Lead_Scoring_Summary_Final.pdf)
* [Dataset](./Leads.csv)

