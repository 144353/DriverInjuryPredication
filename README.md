## Overview

This project predicts whether a traffic crash is likely to result in a suspected serious injury using U.S. crash data from 2019 to 2021. It combines accident, vehicle, person, and distraction-related records, then compares multiple classification models including Logistic Regression, Decision Tree, and Random Forest.

The final results show that handling class imbalance is critical for this task. Among the tested models, Random Forest performed best overall after downsampling, with stronger recall on serious injury cases and a more balanced performance across evaluation metrics.

## Key Features

- Multi-table crash data integration
- Data cleaning and schema alignment across years
- Feature engineering on vehicle, occupant, and crash factors
- Class imbalance handling through downsampling
- Model comparison using accuracy, precision, recall, F1, and ROC/AUC

## Best Model

**Random Forest** was selected as the champion model because it achieved the best overall balance between recall and precision for serious injury prediction.

## Tech Stack

- Python
- pandas
- scikit-learn
- Jupyter Notebook
- SAS Enterprise miner
