# Machine Learning-Logistics_Regression

## Sonar Rock vs Mine Prediction Using Logistic Regression

## About the Project

This project focuses on classifying sonar signals using Machine Learning. It uses sonar data to identify whether an object detected underwater is a Mine or a Rock based on the signals reflected from it.

The main goal of this project is to build a Logistic Regression model that can classify underwater objects by analysing different sonar signal measurements.

## Dataset

The dataset contains 207 records across 61 columns. It includes 60 numerical features representing sonar signal measurements and one target column indicating whether the detected object is a Mine (M) or a Rock (R).

## Analysis

I used Python to explore and prepare the sonar dataset for machine learning. I checked for missing values and identified potential outliers using boxplots and the IQR method. I also applied outlier capping to the numerical features.

I converted the categorical target values into numerical labels using Label Encoding. After that, I separated the input features and target variable.

I used Random Over Sampling to balance the target classes and divided the data into training and testing sets. Then, I built a Logistic Regression model to classify sonar signals.

I also experimented with different random states to compare model accuracy and applied Cross Validation to evaluate the model performance.

## Skills Used

Python, Pandas, NumPy, Matplotlib, Seaborn, Data Cleaning, Outlier Detection, IQR Method, Label Encoding, Random Over Sampling, Train-Test Split, Machine Learning, Logistic Regression and Cross Validation.

## Outcome

This project gave me practical experience in building a classification model using Logistic Regression. I achieved a maximum test accuracy of approximately 93.33% with the selected random state during my experiments.

I also performed Cross Validation and obtained an average score of approximately 79.28%. This helped me understand the importance of evaluating machine learning models using different validation techniques.

Overall, this project helped me improve my understanding of data preprocessing, class balancing, model building and classification techniques.

**Tools:** Python | Jupyter Notebook | Pandas | NumPy | Matplotlib | Seaborn | Scikit-learn | Imbalanced-learn
