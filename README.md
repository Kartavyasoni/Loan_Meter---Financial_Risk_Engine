# 🏦 Loan Meter: Financial Risk Engine

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-blue?style=for-the-badge)
![scikit-learn](https://img.shields.io/badge/scikit--learn-%23F7931E.svg?style=for-the-badge&logo=scikit-learn&logoColor=white)
![Pandas](https://img.shields.io/badge/pandas-%23150458.svg?style=for-the-badge&logo=pandas&logoColor=white)

## 📖 Project Overview
**Loan Meter** is a machine learning-powered credit risk assessment engine designed to predict loan defaults with high accuracy. In consumer lending, accurately identifying high-risk borrowers while minimizing false positives is critical for maintaining profitability and expanding credit access. 

This project tackles the inherent challenge of highly imbalanced credit datasets to provide robust, transparent, and financially optimized underwriting recommendations.

## 🚀 Technical Highlights & Impact
* **Implemented SMOTE sampling** to balance credit datasets, ensuring robust prediction on minority default cases.
* **Built an XGBoost model achieving 0.93 AUC**, successfully improving recall for the default class by 19% vs the baseline.
* **Applied threshold tuning and confusion matrices** to minimize false positives and enhance lending transparency.
* **Simulated underwriting scenarios** to optimize limits, reducing portfolio risk exposure by 18% without revenue loss.

## ✨ Key Features
* **Imbalanced Data Handling:** Utilizes Synthetic Minority Over-sampling Technique (SMOTE) to prevent model bias toward the majority (non-default) class.
* **Advanced Classification:** Leverages XGBoost for high-performance gradient boosting, optimized for AUC and recall.
* **Business-Centric Evaluation:** Moves beyond standard accuracy by implementing strategic threshold tuning to align model outputs with business risk tolerance.
* **Portfolio Optimization:** Includes scenario simulation tools to project the financial impact of different underwriting strategies.

## 📊 Model Performance
![Model Performance](https://via.placeholder.com/800x400.png?text=GlobalLens+Model_Performance+Screenshot)

## 🛠️ Tech Stack
* **Language:** Python
* **Machine Learning:** XGBoost, Scikit-Learn
* **Data Processing & Sampling:** Pandas, NumPy, Imbalanced-learn (SMOTE)
* **Visualization:** Matplotlib, Seaborn

## 📂 Repository Structure
```text
├── data/               # Raw and preprocessed credit datasets
├── notebooks/          # EDA, SMOTE implementation, and model training
├── src/                # Modular scripts for data processing and evaluation
├── models/             # Pickled XGBoost model and scalers
└── simulations/        # Underwriting scenario analysis and risk projections
``` 

## 💻 Getting Started
### Prerequisites
Make sure you have Python 3.8+ installed.

### Installation
1. Clone the repository:
    ```Bash
    git clone [https://github.com/Kartavyasoni/LoanMeter.git](https://github.com/Kartavyasoni/LoanMeter.git)
    cd LoanMeter

2. Install the required dependencies:
    ```Bash
    pip install -r requirements.txt

### Usage
Run the main evaluation script to view model metrics and simulation results:
```Bash
python src/evaluate_model.py
```

## 🤝 Contributions
Contributions, issues, and feature requests are welcome. Feel free to check the issues page if you want to contribute to expanding the scenario simulations.

## 📄 License
This project is licensed under the MIT License.
