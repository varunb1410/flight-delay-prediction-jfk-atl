# Flight Departure Delay Prediction: JFK and ATL

A comparative statistical and machine learning study of flight departure delays at John F. Kennedy International Airport (JFK) and Hartsfield–Jackson Atlanta International Airport (ATL).

## Project Overview

This project predicts whether a domestic flight will be delayed by at least 15 minutes, two hours before its scheduled departure. Historical flight records and weather observations are combined to investigate the influence of operational and meteorological factors on departure delays.

The project uses a common machine learning pipeline for both airports to compare model performance and the predictive contribution of weather features.

## Objectives

- Predict flight departure delays using machine learning.
- Analyze flight delay patterns using exploratory data analysis and statistical tests.
- Investigate the contribution of weather and engineered features.
- Compare model performance across two different airports.
- Evaluate models using chronological data splitting.

## Dataset

The project uses flight records from 2024 and NOAA weather observations.

| Airport | Eligible Flights |
|---|---:|
| JFK | 121,055 |
| ATL | 338,500 |
| Total | 459,555 |

### Data Sources

- [BTS Reporting Carrier On-Time Performance](https://www.transtats.bts.gov/PREZIP/)
- [NOAA Global Hourly Weather Data](https://www.ncei.noaa.gov/products/land-based-station/integrated-surface-database)

Additional information is available in the [dataset documentation](dataset/README.md).

## Methodology

1. Flight and weather data collection.
2. Data cleaning and target variable creation.
3. Temporal integration using a two-hour prediction cutoff.
4. Feature engineering.
5. Chronological data splitting.
6. Exploratory data analysis.
7. Statistical hypothesis testing.
8. Model training and comparison.
9. Model optimization and feature ablation.
10. Threshold selection and final evaluation.
11. Error analysis and feature importance.
12. Model saving and verification.

## Feature Engineering

A total of 20 input features are used before encoding.

| Feature Group | Features |
|---|---|
| Flight | Airline, destination, scheduled duration, distance, hour, weekday, month, weekend |
| Weather | Temperature, dew point, wind speed, visibility, pressure, ceiling, rainfall |
| Engineered | Scheduled traffic density, dew point depression, low visibility, high wind, heavy rain |

## Machine Learning Models

- Logistic Regression
- Decision Tree
- Random Forest
- XGBoost
- LightGBM
- CatBoost

A majority-class classifier is used as the baseline. Additional weighted and deeper model configurations are evaluated during optimization.

## Data Splitting

| Partition | Period |
|---|---|
| Training | January–August 2024 |
| Validation | September–October 2024 |
| Testing | November–December 2024 |

Model selection is based on validation average precision, while classification thresholds are selected by maximizing validation F1-score.

## Results

### Final Model Performance

| Metric | JFK | ATL |
|---|---:|---:|
| Selected Model | XGBoost | Random Forest |
| Decision Threshold | 0.23 | 0.27 |
| Accuracy | 66.10% | 74.02% |
| Precision | 29.72% | 28.35% |
| Recall | 63.47% | 28.59% |
| F1-score | 0.4049 | 0.2847 |
| Balanced Accuracy | 0.6508 | 0.5632 |
| ROC-AUC | 0.7014 | 0.6167 |
| Average Precision | 0.3483 | 0.2567 |

### Baseline Comparison

| Airport | Baseline Accuracy | Baseline AP | Final Model AP |
|---|---:|---:|---:|
| JFK | 81.83% | 0.1817 | 0.3483 |
| ATL | 81.92% | 0.1808 | 0.2567 |

Although the majority baseline achieves higher accuracy, it fails to identify delayed flights. The selected models improve delay detection and average precision.

### Feature Ablation

| Feature Group | JFK AP | ATL AP |
|---|---:|---:|
| Flight Only | 0.2131 | 0.2266 |
| Weather Only | 0.1661 | 0.2362 |
| Flight + Weather | 0.2169 | 0.2683 |
| All Features | 0.2220 | 0.2640 |

## Key Findings

- Weather integration improves predictive performance at both airports, with a larger improvement at ATL.
- XGBoost performs best for JFK, while the deeper Random Forest configuration performs best for ATL under validation-based model selection.
- Both selected models outperform the majority baseline in average precision.
- Engineered features do not necessarily improve performance at every airport.
- Statistical associations between weather and delays do not establish causality.

## Repository Structure

```text
flight-delay-prediction-jfk-atl/
├── README.md
├── requirements.txt
├── .gitignore
├── dataset/
│   └── README.md
├── notebooks/
│   └── flight-delay-prediction-jfk-atl.ipynb
├── models/
│   ├── JFK_model.joblib
│   └── ATL_model.joblib
├── results/
│   ├── final_results.csv
│   └── ablation.csv
└── report/
    └── IEEE Report.pdf
```

## Execution Instructions

The project was implemented using Python in Google Colab.

1. Clone or download this repository.

```bash
git clone https://github.com/varunb1410/flight-delay-prediction-jfk-atl.git
```

2. Open Google Colab.
3. Upload the notebook from the `notebooks` directory.
4. Run the notebook cells sequentially.
5. The notebook installs additional libraries, downloads the required datasets, performs preprocessing, trains models and evaluates their performance.
6. The generated models and results are saved in `/content/flight_project`.
7. The Google Drive export cell can be used to preserve the generated files.

An active internet connection and sufficient storage and memory are required for data collection and model training.

The executed notebook also contains the generated tables, graphs and evaluation outputs for direct review.

## Project Deliverables

- [Implementation Notebook](notebooks/flight-delay-prediction-jfk-atl.ipynb)
- [Final Results](results/final_results.csv)
- [Feature Ablation Results](results/ablation.csv)
- [JFK Trained Model](models/JFK_model.joblib)
- [ATL Trained Model](models/ATL_model.joblib)
- [Final Research Report](report/IEEE%20Report.pdf)

## Project Demonstration Video

https://drive.google.com/file/d/1pYP9CXlOC0djFlI4mLaF7SCuVocRoWZZ/view?usp=sharing

## Limitations

- The study covers two airports and one year of flight records.
- Cancelled flights are excluded.
- Historical weather observations are used rather than weather forecasts.
- Actual weather publication latency is unknown.
- Historical test periods were examined during earlier development and are not a completely independent holdout.
- The models are retrospective research prototypes and are not validated for operational deployment.

## Future Work

- Extend the study to additional airports and years.
- Incorporate real-time weather forecasts and operational information.
- Evaluate the models on a new independent dataset.
- Develop a real-time flight delay prediction system.

## Team Members

- Varun Bhuvanagiri (https://github.com/varunb1410) - SE26MAID002
- Lakshmi Nivas Ilapakurthy (https://github.com/Nivas-2003) - SE26MAID026

**Course:** Essentials of Data Science (CS5113)

**Institution:** Mahindra University

## References

1. Kim, S., and Park, E. (2024). Prediction of flight departure delays caused by weather conditions adopting data-driven approaches. Journal of Big Data. https://doi.org/10.1186/s40537-023-00867-5
2. U.S. Bureau of Transportation Statistics.
3. NOAA National Centers for Environmental Information.
4. Scikit-learn, XGBoost, LightGBM and CatBoost documentation.

## Acknowledgment

ChatGPT was used for code assistance and report formatting.
