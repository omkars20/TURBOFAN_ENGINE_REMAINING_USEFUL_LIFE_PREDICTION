# Turbofan Engine Remaining Useful Life (RUL) Prediction
    
Case Study Predictive Maintenance Using NASA C-MAPSS Data

This repository contains my end to end solution for a technical case study focused on predicting the Remaining Useful Life (RUL) of aircraft turbofan engines using time-series sensor data from NASA’s Prognostics Center of Excellence (C-MAPSS simulation dataset).

The objective is to analyze degradation patterns in engine sensors, engineer informative features, train multiple regression models, and evaluate their performance in the context of predictive maintenance and fleet operations.

This analysis focuses on FD001 (single operating condition, HPC degradation) to develop and validate the full modeling pipeline. The same workflow can be extended to FD002–FD004, which introduce multiple operating regimes and additional fault modes

# Problem Statement

Aircraft engines degrade gradually over time due to wear in internal modules such as compressors and turbines.

Given historical sensor readings collected during each flight cycle, the goal is to:

Predict how many operational cycles remain before an engine fails.

This is a classical prognostics / predictive-maintenance problem.

# Project Structure

turbofan_rul_case_study/
│
├── data/
│   ├── unprocessed/         ( Raw nasa Files)
│   │   ├── readme.txt
│   │   ├── train_FD001.txt
│   │   ├── train_FD002.txt
│   │   ├── train_FD003.txt
│   │   ├── train_FD004.txt
│   │   ├── test_FD001.txt
│   │   ├── test_FD002.txt
│   │   ├── test_FD003.txt
│   │   ├── test_FD004.txt
│   │   ├── RUL_FD001.txt
│   │   ├── RUL_FD002.txt
│   │   ├── RUL_FD003.txt
│   │   └── RUL_FD004.txt
│   │
│   └── processed/
│       ├── train_FD001_processed.csv
│       └── test_FD001_processed.csv
│
├── figures/
│
├── analysis.ipynb
│
├── Turbofan_RUL_Prediction_Case_Study_Report_Omkar_Singh.pdf
│
├── requirements.txt
└── README.md



# Dataset Description

Source: NASA Prognostics Center of Excellence – C-MAPSS Simulation Data

Each row corresponds to one engine cycle under specific operating conditions.

Columns:

unit → Engine ID

cycle → Time step (flight cycle)

op1, op2, op3 → Operational settings

s1 …...  s21 → Sensor measurements

Training trajectories run until failure.
Test trajectories stop before failure, and a separate file provides the true RUL.

# What Is Implemented

The notebook analysis.ipynb contains:

# Data Understanding & EDA

Column semantics

Engine lifespan distributions

Operating regime analysis

Sensor variance inspection

Identification of constant / non-informative sensors

Visualization of degradation trends

# Preprocessing

Removal of constant sensors

Regime clustering

Normalization / scaling

RUL target creation

Train/validation splits

# Feature Engineering

Rolling window means

Rolling slopes (degradation rates)

Time-series aggregation

Trend-based health indicators

# Modeling

Multiple regression models were trained and compared:

Linear Ridge Regression (baseline)

Random Forest Regressor

Gradient Boosting Regressor

Cross-validation was used to assess robustness and avoid overfitting.

# Evaluation

RMSE

MAE

Cross-validation statistics

Model ranking

Interpretation for maintenance planning

# Business Interpretation

Early-warning thresholds

Maintenance scheduling implications

Fleet-level deployment considerations

# Results Summary

Tree-based ensemble models (Random Forest and Gradient Boosting) significantly outperformed linear baselines, indicating strong non-linear relationships between sensor patterns and engine degradation.

Random Forest achieved the best balance of:

predictive accuracy

stability across folds

interpretability for operational use


# Setup Instructions

1️⃣ Create Virtual Environment
whatever name you want to give it
python -m venv <name_you_want> 
source <name_you_want>/bin/activate   # Mac/Linux
# <name_you_want>\Scripts\activate    # Windows

2️⃣ Install Dependencies
pip install -r requirements.txt

3️⃣ Run Notebook

Open:

analysis.ipynb


and execute cells sequentially.

# Deliverables

analysis.ipynb → full technical workflow

Turbofan_RUL_Prediction_Case_Study_Report_Omkar_Singh.pdf → executive summary report

README.md → project documentation

# Notes

Only standard Python data-science libraries were used (pandas, numpy, scikit-learn, matplotlib).

No cloud compute or proprietary tools were required.

All experiments were run locally.