# Hotel Booking Cancellation Prediction

## 1. Project Overview

This project investigates which booking characteristics are useful for predicting whether a hotel reservation will be canceled, using supervised binary classification methods.

Following a shared data foundation and evaluation protocol, the project compares two individual feature selection approaches:

- **Embedded Feature Selection:** Random Forest feature importance via `SelectFromModel` (Salih).
- **Filter Feature Selection:** Mutual Information via `SelectKBest` (Yusuf).

A full-feature Random Forest model (without feature selection) is also evaluated as a common reference, alongside a `DummyClassifier` baseline and base/ensemble classifiers.

## 2. Dataset

The project uses the **Hotel Booking Demand** dataset.

- **Target variable:** `is_canceled` (Binary classification)
- **Observations:** 119,390 rows
- **Original columns:** 32 columns (25 features retained after excluding leakage/post-booking columns and `company`; 15 numeric, 10 categorical)
- **Positive class:** Canceled bookings (`is_canceled = 1`, ~37.04%)
- **Negative class:** Non-canceled bookings (`is_canceled = 0`, ~62.96%)

The dataset contains information about hotel reservations, including lead time, hotel type, customer type, deposit type, market segment, country of origin, special requests, and other booking attributes.

**Dataset source and license:**
- **Original publication (IEEE):** N. Antonio, A. de Almeida, and L. Nunes, "Hotel booking demand datasets," *Data in Brief*, vol. 22, pp. 41–49, Feb. 2019, doi: `10.1016/j.dib.2018.11.126`.
- **Kaggle mirror:** https://www.kaggle.com/datasets/jessemostipak/hotel-booking-demand
- **License:** Creative Commons Attribution 4.0 International (CC BY 4.0)

The dataset file is stored at `data/hotel_bookings.csv`. For full column definitions, types, missing percentages, and leakage exclusions, see [DATA_DICTIONARY.md](DATA_DICTIONARY.md).

## 3. Project Structure

```text
temiz sayfa/
│
├── data/
│   ├── hotel_bookings.csv
│   ├── common_config.json
│   ├── common_split_indices.npz
│   ├── model_results/
│   └── results/
│       ├── final_model_comparison.csv
│       ├── full_feature_cv_results.csv
│       ├── full_feature_rf_tuning.csv
│       ├── salih_cv_results.csv
│       ├── salih_feature_importance.csv
│       ├── salih_final_comparison.csv
│       ├── salih_final_test_results.csv
│       ├── salih_rf_tuning.csv
│       ├── yusuf_cv_results.csv
│       ├── yusuf_feature_importance.csv
│       ├── yusuf_final_comparison.csv
│       ├── yusuf_final_test_results.csv
│       └── yusuf_rf_tuning.csv
│
├── figures/
│   ├── 01_numeric_distributions.png
│   ├── 02_cancellation_rate_by_lead_time.png
│   ├── 03_cancellation_rate_by_hotel.png
│   ├── 04_cancellation_rate_by_customer_type.png
│   ├── 05_cancellation_rate_by_deposit_type.png
│   ├── 06_cancellation_rate_by_market_segment.png
│   ├── 07_correlation_matrix.png
│   ├── 08_salih_top15_feature_importances.png
│   └── 09_yusuf_top15_feature_importances.png
│
├── notebooks/
│   ├── 01_Data_Understanding_EDA.ipynb
│   ├── 02_Common_Data_Preparation.ipynb
│   ├── 03_Salih_Modeling.ipynb
│   ├── 04_Yusuf_Modeling.ipynb
│   └── 05_Final_Comparison.ipynb
│
├── src/
│   └── preprocessing.py
│
├── DATA_DICTIONARY.md
├── README.md
└── requirements.txt
└── DualCore_FEE308_ProjectReport.pdf
└── slides.pptx
└── video.mp4
```

## 4. Methodology

The project follows a shared data preparation and evaluation protocol to ensure a fair, leak-free comparison between models.

### Data Preparation

- **Leakage & excluded columns:** `is_canceled` (target), `reservation_status`, `reservation_status_date`, `assigned_room_type`, `booking_changes`, `days_in_waiting_list`, and `company` (dropped due to >94% missing values).
- **Train-test split:** Stratified 80/20 split (`random_state=42`), saved in `data/common_split_indices.npz` and used identically by all notebooks.
- **Preprocessing (`src/preprocessing.py`):**
  - Numerical features (15): median imputation + `StandardScaler`.
  - Categorical features (10, including `agent`): most-frequent imputation + `OneHotEncoder(handle_unknown="ignore")`.
- All preprocessing and feature selection steps are fitted inside `scikit-learn` `Pipeline` objects within each cross-validation fold.
- Class imbalance is handled inside the training folds using `class_weight="balanced"` / `"balanced_subsample"`.

### Feature Selection Approaches

**Salih – Embedded Method**

Uses `SelectFromModel` with a `RandomForestClassifier` (`threshold="mean"`), selecting an average of 40 features across CV folds and 42 features on the full training set.

**Yusuf – Filter Method**

Uses `SelectKBest` with `mutual_info_classif` (with a discrete feature mask for mixed numeric and one-hot encoded categorical features) to select the top `k=40` features.

**Common Reference**

A full-feature Random Forest model using all 563 encoded features is included as a common reference.

### Machine Learning Models

Each individual modeling notebook evaluates:

- **Dummy baseline:** `DummyClassifier(strategy="most_frequent")`
- **Base models:** `LogisticRegression`, `DecisionTreeClassifier`
- **Ensemble models:** `RandomForestClassifier`, `ExtraTreesClassifier`

`RandomForestClassifier` hyperparameters (`max_depth` in `[12, 16]`, `min_samples_leaf` in `[10, 20]`) are tuned using `GridSearchCV` on the training data only.

### Evaluation Metrics

Models are evaluated using 5-fold Stratified Cross-Validation (`random_state=42`, `shuffle=True`) across four metrics:

- **F1-score** (primary metric)
- **PR-AUC** (`average_precision`)
- **Recall**
- **Precision**

Cross-validation scores are reported as `mean ± std`, and the held-out test set is evaluated once at the end.

## 5. Final Results

The final cross-validation (`mean ± std`) and held-out test results from `data/results/final_model_comparison.csv` are summarized below:

| Model | Features | CV F1 (Mean ± Std) | Test F1 | Test PR-AUC | Test Recall | Test Precision |
|---|---:|---:|---:|---:|---:|---:|
| **Salih – Embedded RF** | 42 | **0.8225 ± 0.0031** | **0.8234** | **0.9166** | **0.8527** | 0.7960 |
| **Yusuf – Mutual Information RF** | 40 | 0.7927 ± 0.0046 | 0.7867 | 0.8925 | 0.7804 | 0.7930 |
| **Full-feature RF** | 563 | 0.7984 ± 0.0028 | 0.7969 | 0.8967 | 0.7728 | **0.8227** |

The Embedded Random Forest model (Salih) achieved the highest CV and test F1-score, PR-AUC, and recall while using only 42 features compared to 563 in the full-feature reference model. The full-feature model achieved the highest precision.

Key EDA visualizations and top-15 feature importance plots for both models are saved in `figures/`.

## 6. Installation

Python 3.12 or a compatible Python 3 version is recommended (tested on Python 3.13).

Clone or download the project repository and install the required packages:

```bash
pip install -r requirements.txt
```

## 7. How to Run the Project

Run the notebooks in the following order:

1. `01_Data_Understanding_EDA.ipynb`
2. `02_Common_Data_Preparation.ipynb`
3. `03_Salih_Modeling.ipynb`
4. `04_Yusuf_Modeling.ipynb`
5. `05_Final_Comparison.ipynb`

Start Jupyter from the `notebooks` directory so that relative data and module paths (`../data/...`, `../src/...`) resolve properly:

```bash
cd notebooks
jupyter notebook
```

Open each notebook in the specified order and execute all cells from top to bottom. Note that `03_Salih_Modeling.ipynb` and `04_Yusuf_Modeling.ipynb` can be run in either order after `02_Common_Data_Preparation.ipynb`, and `05_Final_Comparison.ipynb` aggregates their saved CSV outputs.

## 8. Reproducibility

The project uses a fixed `random_state = 42` and a shared stratified train-test split (`80/20`) with 5-fold Stratified Cross-Validation.

The following files support reproducibility:

- `data/common_config.json`
- `data/common_split_indices.npz`
- `src/preprocessing.py`
- `requirements.txt`

Model results and comparison tables are saved as CSV files in `data/results/`.

## 9. Limitations

- The dataset reflects two hotels in Portugal (2015–2017) and may not generalize equally well to other regions or booking periods.
- Feature importance indicates predictive contribution, not causal relationships.
- Model performance varies across booking categories (e.g., `No Deposit` bookings and `Online TA` segments show higher error rates than `Non Refund` bookings).
- No unique booking ID is present in the dataset, so exact duplicate rows cannot be definitively separated from group bookings.

## 10. Authors

- **Salih** – Embedded Feature Selection (`SelectFromModel`) and Random Forest Modeling (`03_Salih_Modeling.ipynb`)
- **Yusuf** – Mutual Information Feature Selection (`SelectKBest`) and Random Forest Modeling (`04_Yusuf_Modeling.ipynb`)

**Course:** FEE308 – Data Mining
