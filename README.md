# Customer Segmentation and Repeat Purchase Prediction in E-Commerce using Machine Learning and Explainable AI

Code for the MSc Data Science thesis at IU International University of Applied Sciences.

## Data
UCI Machine Learning Repository, Online Retail dataset (Chen, 2015):
https://archive.ics.uci.edu/dataset/352/online+retail
Download Online Retail.xlsx and put it in the project folder.
The raw file is not included here.

## How to run
Run the notebooks in this order:
1. Thesis_Data_Cleaning.ipynb - cleaning and the one-hour reversal rule
2. Thesis_Feature_Engineering.ipynb - cut-off date, RFM features, K-Means segmentation
3. Thesis_Modelling.ipynb - the three models, cross-validation, SHAP, lift, t-test

## Requirements
pandas, numpy, scikit-learn, xgboost, shap, matplotlib, joblib, scipy

## Results
The CSV files hold the model comparison and the SHAP results.
The PNG files are Fig. 3.2 and Fig. 4.3 of the thesis.
