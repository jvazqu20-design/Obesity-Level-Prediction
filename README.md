
# Predicting Obesity Levels Using Machine Learning

**Author:** Jennifer Vazquez  
**Course:** ITCS 3156 – Introduction to Machine Learning  
**University:** University of North Carolina at Charlotte  
**Semester:** Fall 2026

## Project Overview

This project investigates the effectiveness of machine learning algorithms in classifying obesity levels using demographic, lifestyle, and health characteristics.

The project includes exploratory data analysis, data preprocessing, feature standardization, model training, hyperparameter optimization, and performance evaluation.

## Dataset

The Diabetes Health Indicators Dataset is derived from the 2015 Behavioral Risk Factor Surveillance System (BRFSS).

- Original observations: 253,680
- Observations after preprocessing: 229,781
- Predictive features: 21
- Target classes: 4

The four target classes are Underweight, Healthy Weight, Overweight, and Obesity.

BMI was used to construct the target variable and was excluded from the predictive features to prevent direct data leakage.

Dataset source: [Diabetes Health Indicators Dataset – Kaggle](https://www.kaggle.com/datasets/alexteboul/diabetes-health-indicators-dataset)

## Machine Learning Algorithms

- K-Nearest Neighbors (KNN)
- Softmax Regression
- Gaussian Naive Bayes
- Majority-Class Baseline

## Methodology

1. Data collection and quality assessment
2. Exploratory data analysis and visualization
3. Target variable creation
4. Data preprocessing and duplicate handling
5. Group-aware training, validation, and testing splits
6. Feature standardization
7. Model training and hyperparameter optimization
8. Training dataset size experiments
9. Final model evaluation

## Final Test Results

| Model | Accuracy | Macro F1-Score |
|---|---:|---:|
| Majority-Class Baseline | 36.89% | 0.1348 |
| K-Nearest Neighbors | 46.47% | 0.3404 |
| Softmax Regression | 46.39% | 0.3386 |
| Gaussian Naive Bayes | 44.14% | 0.3321 |

Softmax Regression was selected based on validation performance and demonstrated a strong balance between classification performance and computational efficiency.

## Technologies Used

- Python 3.9.19
- Jupyter Notebook
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn

## How to Run the Project

1. Clone or download this repository.
2. Download the dataset from the Kaggle link provided above.
3. Extract `diabetes_012_health_indicators_BRFSS2015.csv` and place it in the same directory as the Jupyter Notebook.
4. Install the required dependencies using `pip install -r requirements.txt`.
5. Open `Obesity_Level_Prediction.ipynb` in Jupyter Notebook.
6. Restart the kernel and execute all cells in order.

## Limitations

The models demonstrate limitations related to class imbalance, feature representation, self-reported survey data, and limited predictive information.

This project classifies existing BMI-derived weight categories rather than predicting future obesity development. It is intended for educational research and should not be used for clinical diagnosis.

## Acknowledgements

The CDC and Alex Teboul are acknowledged for providing the dataset.

Additional references and acknowledgements are included in the Jupyter Notebook.
