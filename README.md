# Data Analytics and Pattern Recognition Projects

Python notebooks from my Data Analytics (STTHK2113) and Pattern Recognition courses at Universiti Utara Malaysia, plus an Orange Data Mining workflow. Each notebook keeps its outputs, so charts and results can be viewed directly on GitHub.

## Data Analytics

| Notebook | Topic | Methods |
|---|---|---|
| [01 – Data cleaning and preprocessing](data-analytics/01-data-cleaning-and-preprocessing.ipynb) | Assignment 1 | Missing values, duplicates, outliers, encoding, scaling |
| [02 – Descriptive analytics and association rules](data-analytics/02-descriptive-analytics-and-association-rules.ipynb) | Assignment 2 | Descriptive statistics, visualisation, Apriori |
| [03 – Arrhythmia dataset preparation](data-analytics/03-arrhythmia-classification.ipynb) | Prepare and explore a cardiac arrhythmia dataset | Missing-value imputation, encoding, scaling, descriptive statistics |
| [04 – Customer segmentation](data-analytics/04-customer-segmentation-kmeans.ipynb) | Group customers by income and spending | K-means clustering |
| [05 – Market basket analysis](data-analytics/05-market-basket-analysis-apriori.ipynb) | Find items often bought together | Apriori, association rules (mlxtend) |
| [06 – Website traffic forecasting](data-analytics/06-website-traffic-forecasting-arima.ipynb) | Forecast daily website traffic | ARIMA time series, RMSE and MAE |

## Pattern Recognition

| Notebook | Topic | Methods |
|---|---|---|
| [01 – Introduction to pattern recognition](pattern-recognition/01-introduction-to-pattern-recognition-iris.ipynb) | Patterns in the Iris dataset | Descriptive statistics, visualisation |
| [02 – Decision tree splits](pattern-recognition/02-decision-tree-gini-split.ipynb) | Choosing the best split for a loan decision | Gini impurity, tree-based models |
| [03 – HR attrition prediction](pattern-recognition/03-hr-attrition-neural-network.ipynb) | Predict which employees will leave | Neural network (MLPClassifier), parameter tuning |

## Orange Data Mining

[`orange-iris-classification/`](orange-iris-classification/): an Orange workflow (`.ows`) that classifies Iris flowers, with the public Iris dataset.

## Tools

Python, pandas, NumPy, Matplotlib, seaborn, scikit-learn, mlxtend, statsmodels, Google Colab, Orange

> Course datasets are not included. Open a notebook on GitHub to see its results, or open it in Google Colab and upload the matching dataset to run it.
