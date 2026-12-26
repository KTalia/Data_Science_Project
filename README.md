# How early can machine learning identify students at risk of dropping out?

A three-stage study from enrolment to the end of the second semester.

**Talia Kastrati** · DS 502 Data Science in Python · International Balkan University, Skopje
Mentor: Asst. Prof. Dr. Neslihan Ademi

## Notebooks

| Notebook | Content | Open |
|---|---|---|
| [Assignment 1](Assignment_1_Dataset_Exploration.ipynb) | Dataset exploration: source, variables, features by stage, first patterns | [Colab](https://colab.research.google.com/github/KTalia/Data_Science_Project/blob/main/Assignment_1_Dataset_Exploration.ipynb) |
| [Assignment 2](Assignment_2_Preprocessing.ipynb) | Preprocessing: leakage risk, missing records, single split, encoding and scaling | [Colab](https://colab.research.google.com/github/KTalia/Data_Science_Project/blob/main/Assignment_2_Preprocessing.ipynb) |
| [Assignment 3](Assignment_3_Machine_Learning.ipynb) | Machine learning: models at three stages, information vs. complexity, checks | [Colab](https://colab.research.google.com/github/KTalia/Data_Science_Project/blob/main/Assignment_3_Machine_Learning.ipynb) |
| [Assignment 4](Assignment_4_Advanced_Methods.ipynb) | Advanced methods: SHAP, fairness, suitability of SHAP | [Colab](https://colab.research.google.com/github/KTalia/Data_Science_Project/blob/main/Assignment_4_Advanced_Methods.ipynb) |
| [Final project](Final_Project_Dropout_Analysis.ipynb) | The complete analysis behind the report | [Colab](https://colab.research.google.com/github/KTalia/Data_Science_Project/blob/main/Final_Project_Dropout_Analysis.ipynb) |

## Main results

Logistic Regression on 701 test students, of whom 270 dropped out:

| Stage | PR-AUC | Dropouts found | False alarms |
|---|---|---|---|
| Enrolment | 0.817 | 202 (75%) | 92 |
| After semester 1 | 0.940 | 230 (85%) | 26 |
| After semester 2 | 0.952 | 232 (86%) | 23 |

Adding the semester 1 results raises PR-AUC by about 0.12. Replacing Logistic Regression with Random Forest or XGBoost brings no clear gain.

## How to run

Open a notebook in Colab and choose **Runtime > Run all**. Each notebook runs on its own and downloads the data from UCI if `data.csv` is not present. Assignment 3 and the final notebook take a few minutes.

To run locally: Python 3 with `pandas`, `numpy`, `matplotlib`, `scikit-learn` and `xgboost`. Results for Random Forest, XGBoost and SHAP can differ slightly between library versions and computers.

## Data

Realinho, V., Vieira Martins, M., Machado, J., & Baptista, L. (2021). *Predict Students' Dropout and Academic Success* [Data set]. UCI Machine Learning Repository. https://doi.org/10.24432/C5MC89

`data.csv` is an unchanged copy, shared under the [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) licence.
