# Unsupervised Machine Learning for AML Transaction Monitoring

**Project status:** Ongoing

## Overview

Confirmed money laundering labels are often scarce in practice. Financial institutions also need to judge what counts as unusual activity in the context of their customers, products, and typical transaction patterns.

This project explores whether unsupervised machine learning can help prioritise transactions for anti-money laundering (AML) review. I compare a K-means baseline with Isolation Forest to see how well their anomaly scores surface labelled laundering transactions.

Both models are fitted without laundering labels. I use validation labels to select model settings and alert thresholds, then use test labels to measure performance on a later period. The train, validation, and test sets are split chronologically.

## Dataset

I use the [LI-Small subset of IBM’s Synthetic Anti-Money Laundering Transactions dataset](https://www.kaggle.com/datasets/ealtman2019/ibm-transactions-for-anti-money-laundering-aml?resource=download&select=LI-Small_Trans.csv). The dataset contains simulated financial transactions with labels that identify transactions associated with laundering activity.

## Repository files

- Data Cleaning, Enrichment and Exploration.ipynb — Cleans and explores the transaction data and adds historical exchange rates.
- Feature Engineering.ipynb — Creates features related to transaction behaviour and account history.
- Data Preprocessing.ipynb — Transforms features and prepares chronological training, validation, and test sets.
- K-means Model (Baseline).ipynb — Builds and evaluates a K-means baseline for transaction anomaly detection
