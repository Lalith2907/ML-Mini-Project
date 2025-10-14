Crime Incident Hotspot Prediction
=================================

Project Overview
----------------

This project predicts crime hotspots in Chicago using historical crime data (2012-2017) and geospatial features to aid law enforcement in strategic resource allocation.

Team Members
------------

-   Alamuru Lalith Sai Reddy

-   Ameya Khanzode

Problem Statement
-----------------

Use historical crime data and geospatial features to predict the likelihood of crimes in different city areas, aiding law enforcement in resource allocation and proactive policing strategies.

Dataset
-------

-   Source: [Chicago Crimes Dataset (2012-2017)](https://www.kaggle.com/datasets/currie32/crimes-in-chicago)

-   Size: ~1.5 million crime records

-   Features: 22 columns including location data (Latitude, Longitude, District, Ward, Beat, Community Area), temporal data (Date), crime details (Primary Type, Description), and incident flags (Arrest, Domestic)

Approach
--------

1\. Data Preprocessing
----------------------

-   Cleaning: Removed unnecessary columns (Unnamed: 0, IUCR, FBI Code, ID, Case Number, X/Y Coordinates, Updated On)

-   Missing Values Handling:

    -   Dropped records with null/zero geographic coordinates

    -   Filled administrative boundaries (Beat, District, Ward, Community Area) with mode values

    -   Imputed categorical variables with mode values

    -   Set boolean variables (Arrest, Domestic) to False for missing values

-   Temporal Feature Extraction: Hour, Day, Month, Year, DayOfWeek, IsWeekend, IsNight

-   Spatial Grid Creation: Created 0.01-degree grid cells with unique Grid_IDs

2\. Hotspot Label Creation
--------------------------

-   Method: Grid-based crime density calculation

-   Aggregation: Counted crimes per grid cell per month

-   Threshold: Top 40% of crime-dense areas labeled as hotspots (configurable percentile)

-   Target Variable: Binary classification (1 = Hotspot, 0 = Non-hotspot)

3\. Feature Engineering
-----------------------

15 key features for modeling:

-   Geospatial: Grid_Lat, Grid_Lon, Beat, District, Ward, Community Area

-   Temporal: Month, DayOfWeek, Hour, IsWeekend, IsNight

-   Crime Characteristics: Arrest rate (mean), Domestic rate (mean), Primary_Type_Encoded

-   Aggregation Strategy: Features aggregated per grid-period combination

4\. Models Implemented
----------------------

All models trained with class balancing to handle imbalanced data:

Logistic Regression
-------------------

-   Solver: lbfgs, max_iter=1000

-   Class weight: balanced

-   Regularization: C=1.0

Support Vector Machine (SVM)
----------------------------

-   Kernel: RBF

-   Gamma: scale

-   Class weight: balanced

Random Forest Classifier
------------------------

-   Trees: 100-200, max_depth: 10/20/None

-   Min samples split: 2/10, Min samples leaf: 1/5

-   Class weight: balanced

XGBoost Classifier
------------------

-   Trees: 100-200, max_depth: 5/10

-   Learning rate: 0.01/0.1/0.2

-   Subsample: 0.8/1.0, colsample_bytree: 0.8/1.0

-   Scale_pos_weight: calculated from class distribution

5\. Evaluation Strategy
-----------------------

-   Split: 80-20 train-test split with stratification

-   Scaling: StandardScaler applied for Logistic Regression and SVM

-   Metrics: Accuracy, Precision, Recall, F1-Score

-   Validation: Checked for overfitting by comparing train vs test accuracy

* * * * *

Setup Instructions
------------------

Prerequisites
-------------

-   Python 3.8+

-   Jupyter Notebook

Required Libraries
------------------

text

`pandas>=1.5.0 numpy>=1.23.0 matplotlib>=3.6.0 seaborn>=0.12.0 scikit-learn>=1.2.0 xgboost>=1.7.0 `

Installation
------------

Clone the repository:

bash

`git clone https://github.com/Lalith2907/ML-Mini-Project.git  cd crime-hotspot-prediction `

Install dependencies:

bash

`pip install -r requirements.txt `

Download the dataset:

-   Go to [Kaggle Dataset](https://www.kaggle.com/datasets/currie32/crimes-in-chicago)

-   Download `Chicago_Crimes_2012_to_2017.csv`

-   Place it in the project root directory

* * * * *

Results
-------

Model Performance Summary
-------------------------

| Model | Train Accuracy | Test Accuracy | Precision | Recall | F1-Score |
| --- | --- | --- | --- | --- | --- |
| Logistic Regression | 0.6742 | 0.6781 | 0.5785 | 0.7184 | 0.6409 |
| SVM | 0.8740 | 0.8551 | 0.7743 | 0.8999 | 0.8324 |
| Random Forest | 0.9771 | 0.8997 | 0.8740 | 0.8754 | 0.8747 |
| XGBoost | 0.9999 | 0.9356 | 0.9155 | 0.9244 | 0.9199 |

Best Model: XGBoost with F1-Score of 0.9199

* * * * *

Key Findings
------------

-   Geographic Features Dominate: Latitude, Longitude, and administrative boundaries (District, Ward, Beat) are the strongest predictors of crime hotspots

-   Temporal Patterns: Crime density varies significantly by month and hour of day; weekend and nighttime periods show distinct patterns

-   Feature Importance (from tree-based models): Top 5 features: Grid_Lat, Grid_Lon, District, Ward, Hour

-   Spatial Accuracy: Model successfully identifies high-risk geographic areas with minimal false positives

-   Generalization: Train-test accuracy difference < 10%, indicating good model generalization

* * * * *

Visualizations
--------------

-   Hotspot Distribution Map: Geographic scatter plot showing actual hotspot locations

-   Crime Count Distribution: Histogram with hotspot threshold line

-   Temporal Patterns: Monthly trends, weekend vs weekday, night vs day analysis

-   Correlation Heatmap: Feature correlations with hotspot labels

-   Model Comparison Charts: Bar charts comparing all performance metrics

-   Confusion Matrices: 2x2 grids for all four models

-   Feature Importance: Horizontal bar charts for Random Forest and XGBoost

-   Spatial Predictions: Actual vs predicted hotspot maps with outlier filtering

* * * * *

Exploratory Data Analysis Insights
----------------------------------

-   Dataset Size: 1.5M+ records across 5+ years

-   Missing Data: ~0.5% missing coordinates, handled by removal

-   Grid Resolution: 0.01-degree cells create fine-grained spatial analysis

-   Class Distribution: 40-60 split (configurable via threshold_percentile)

-   Outlier Handling: IQR method applied for geographic outliers in visualizations

* * * * *

Challenges Faced
----------------

-   Large Dataset Processing: Solution---efficient pandas operations, grid-based aggregation

-   Class Imbalance: Solution---stratified sampling, class_weight='balanced', scale_pos_weight

-   Computational Cost: Solution---optimized hyperparameters, n_jobs=-1

-   Spatial Discretization: Solution---experimented with grid sizes (0.01-degree chosen for balance)

-   Feature Aggregation: Solution---grid-period aggregation, mean/mode statistics per cell

-   Geographic Outliers: Solution---IQR-based filtering for visualizations (not for modeling)

* * * * *