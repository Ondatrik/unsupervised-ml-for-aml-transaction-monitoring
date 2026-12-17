# Unsupervised Machine Learning for AML Transaction Monitoring

## Overview

Confirmed money laundering labels are often scarce in practice. Financial institutions also need to judge what counts as unusual activity in the context of their customers, products, and typical transaction patterns.

This project explores whether unsupervised machine learning can help prioritise transactions for anti-money laundering (AML) review. I compare a K-means baseline with Isolation Forest to see how well their anomaly scores surface labelled laundering transactions.

Both models are fitted without laundering labels. For K-means, I select the number of clusters using silhouette scores on the training set, then use validation F1 to choose the alert threshold. For Isolation Forest, I use validation F1 to select both the model configuration and its alert threshold. I then apply each model’s selected threshold to the chronological test set and use the test labels to measure performance.

## Dataset

I use the [LI-Small subset of IBM’s Synthetic Anti-Money Laundering Transactions dataset](https://www.kaggle.com/datasets/ealtman2019/ibm-transactions-for-anti-money-laundering-aml?resource=download&select=LI-Small_Trans.csv). It contains simulated financial transactions with labels identifying transactions associated with laundering activity.

## Repository files

- **Data Cleaning, Enrichment and Exploration.ipynb** — Cleans and explores the transaction data and adds historical exchange rates.
- **Feature Engineering.ipynb** — Creates features related to transaction behaviour and account history.
- **Data Preprocessing.ipynb** — Transforms features and prepares chronological training, validation, and test sets.
- **K-means Model (Baseline).ipynb** — Builds and evaluates a K-means baseline for transaction anomaly detection.
- **Isolation Forest.ipynb** — Compares six Isolation Forest configurations and evaluates the selected model on the test set.

## How to run

1. Install the Python dependencies.

   ```bash
   pip install jupyter pandas numpy matplotlib seaborn scikit-learn yfinance
2. Download LI-Small_Trans.csv from the dataset link above and place it in the same directory as the notebooks.
3. Start Jupyter from that directory and run the notebooks in the following order. Each of the first three notebooks writes the CSV files needed by the next stage.
   
| Order | Notebook | Output |
| ---: | --- | --- |
| 1 | `Data Cleaning, Enrichment and Exploration.ipynb` | `data_cleaned.csv` |
| 2 | `Feature Engineering.ipynb` | `data_for_processing.csv` |
| 3 | `Data Preprocessing.ipynb` | `train.csv`, `validation.csv`, `test.csv` |
| 4 | `K-means Model (Baseline).ipynb` | Test metrics and plots |
| 5 | `Isolation Forest.ipynb` | Test metrics and plots |

The first notebook requires internet access to retrieve historical exchange rates from Yahoo Finance. Both modelling notebooks use the same processed datasets and can be run independently after preprocessing

## Model performance

F1 is the primary metric because it summarises precision and recall for the rare laundering class.

| Model | Test F1 | Anomaly score |
| --- | ---: | --- |
| K-means | 0.006 | Distance to the nearest centroid |
| Isolation Forest | 0.012 | Ease of isolation across random trees |

## Conclusion

Isolation Forest achieved a higher test F1 than K-means, but both models had limited value as standalone detectors on this dataset. At their respective validation-selected thresholds, K-means detected 13 of 751 labelled laundering transactions from 3 889 alerts, while Isolation Forest detected 38 of 751 from 5 838 alerts. Isolation Forest found 25 additional labelled transactions and generated 1 949 additional alerts. Precision improved from 0.33% to 0.65%, and recall increased from 1.73% to 5.06%. Labelled laundering was about nine times as prevalent among the alerts as in the test set overall, yet most alerts were false positives and most labelled laundering transactions went undetected.

The results show that anomaly scores based on the engineered transaction and account-history features captured some laundering signal, with limited coverage at the selected thresholds. Some laundering patterns may be easier to detect when transactions are examined together across accounts or over time. A follow-up project could test whether graph-based features or models improve detection by capturing those relationships.
