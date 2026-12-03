# Credit Card Fraud Detection

**Khanum Nawra Attar** · Data Mining Project

Of the 107,912 transactions in the test set, only 429 were labeled as fraud. This project compares three models to answer a practical question. If flagged transactions enter a review queue, how many fraud cases will reviewers find, and how many false alerts will they handle?

**Random Forest performed best in this experiment.** Of the 318 transactions it flagged, 243 were fraudulent and 75 were legitimate. It missed 186 fraud cases.

![Comparison of ROC-AUC and average precision across the three models](assets/perbandingan-model.png)

## Data and Analysis Workflow

The project uses the *Credit Card Fraud Prediction* dataset from Kaggle, with `is_fraud` as the binary target (`1` = fraud). The report describes a source dataset of 555,719 transactions. The notebook used for evaluation loaded 539,561 rows and 23 columns. The reason for the difference is unknown. All results in this repository follow the notebook output.

1. **Data preparation.** The notebook calculated the distance between the cardholder and the merchant using the Haversine formula, encoded 14 transaction categories as binary indicators, and removed one row with missing values. The resulting dataset contained 539,560 transactions.
2. **Feature selection.** The models used the transaction amount, Unix timestamp, cardholder-to-merchant distance, and transaction category indicators. Card numbers, cardholder identifiers, the original coordinates, and the target label were excluded from the input features.
3. **Model training.** The notebook standardized the features, then split the data into 80% training and 20% testing using stratified random sampling (`random_state=42`). Random Forest used 100 trees and trained on labeled transactions. Isolation Forest trained on the full training set without labels, with `contamination=0.01`. The Autoencoder trained only on legitimate transactions and flagged test transactions whose reconstruction error exceeded the 95th percentile of reconstruction errors in the test set.
4. **Evaluation.** Average precision (AP) measures how well each model ranks fraudulent transactions. The notebook labels this metric “AUC-PR” and computes it with `average_precision_score`. Precision, recall, and F1 are reported for the fraud class at each model’s decision threshold.

## Test Set Results

| Model | AP | ROC-AUC | Precision | Recall | F1 | Accuracy |
|---|---:|---:|---:|---:|---:|---:|
| Random Forest | **0.6824** | **0.9438** | 76.42% | 56.64% | 0.6506 | 99.76% |
| Isolation Forest | 0.0996 | 0.8169 | 18.11% | 45.69% | 0.2594 | 98.96% |
| Autoencoder | 0.0681 | 0.6897 | 3.22% | 40.56% | 0.0597 | 94.92% |

| Model | Fraud cases detected | Fraud cases missed | Legitimate transactions flagged | Legitimate transactions correctly classified |
|---|---:|---:|---:|---:|
| Random Forest | 243 | 186 | 75 | 107,408 |
| Isolation Forest | 196 | 233 | 886 | 106,597 |
| Autoencoder | 174 | 255 | 5,222 | 102,261 |

### Interpretation

- A model that classified every transaction as legitimate would achieve 99.60% accuracy while missing all 429 fraud cases. AP, recall, and false alert counts therefore give a clearer picture of fraud detection performance.
- Random Forest detected 47 more fraud cases than Isolation Forest and generated 811 fewer false alerts. The Autoencoder generated 5,396 alerts to identify 174 fraud cases. Most transactions it flagged as unusual were labeled as legitimate.
- Random Forest still missed 43.36% of fraud cases. A follow-up experiment could select a decision threshold based on review capacity and the cost of missed fraud, then evaluate it on transactions from a later period.

### Evaluation Limitations

The report’s conclusion focuses on Random Forest and Isolation Forest. The notebook also includes results for the Autoencoder. The implementation details here follow the code, including Isolation Forest’s use of the full training set.

The notebook fitted the scaler before splitting the data, so test set statistics influenced feature scaling. It also used the test set’s reconstruction errors to select the Autoencoder threshold. A follow-up evaluation should split transactions chronologically, fit the scaler on the training set, and select the threshold on a separate validation set.

## Repository Structure

| File | Description |
|---|---|
| [notebook.ipynb](notebook.ipynb) | Analysis notebook with the original evaluation outputs. The portfolio version omits individual transaction previews and the manual input simulation cell. |
| [dashboard/dashboard.py](dashboard/dashboard.py) | Interactive Streamlit dashboard for comparing metrics and exploring each model’s classification results. |
| [data/evaluasi.csv](data/evaluasi.csv) | AP, ROC-AUC, and the four confusion matrix counts for each model, taken from the notebook. |
| [assets/perbandingan-model.png](assets/perbandingan-model.png) | Model comparison chart from the notebook. |
| [requirements.txt](requirements.txt) | Python dependencies for the dashboard. |

## Run the Dashboard

From the project’s root folder, run the following commands in a Windows terminal. The dashboard reads the included evaluation results, so it can run without the raw transaction CSV or model retraining.

```powershell
py -3.11 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m streamlit run dashboard/dashboard.py
```

Open the local URL displayed by Streamlit. Select a metric to compare the three models, then select a model to view its confusion matrix. To deploy on Streamlit Community Cloud, use the project folder as the repository root and set `dashboard/dashboard.py` as the main file.

## Rerun the Notebook

Place the CSV used in the original experiment alongside the notebook and name it exactly `fraud test.csv`. The raw dataset and trained model weights are not included. Using the Python 3.11 environment created above, run the following commands from the project’s root folder.

```powershell
.\.venv\Scripts\python.exe -m pip install jupyterlab numpy pandas matplotlib seaborn scikit-learn tensorflow
.\.venv\Scripts\python.exe -m jupyterlab notebook.ipynb
```

Retraining results may vary with the dataset or library versions. The original notebook also leaves the Autoencoder’s training seed unspecified. The dashboard displays the saved experiment results from `data/evaluasi.csv`.