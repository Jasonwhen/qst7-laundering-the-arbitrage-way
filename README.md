# Laundering the Arbitrage Way: Currency Timing in Illicit Transactions

Boston University · QST843 Big Data Analytics for Business · Team 7 · Fall 2026

[Open the final notebook](QST7-Laundering-the-Arbitrage-Way-Currency-Timing-in-Illicit-Transactions.ipynb)

## Project overview

We analyzed nearly 180 million synthetic bank transactions to understand whether
currency, timing, transaction size, and payment format help distinguish
transactions labeled as money laundering. We used PySpark on Google Cloud
Dataproc to clean and analyze the data, then compared logistic regression
models with and without currency features on held-out dates.

## Key findings

- ACH accounted for 88.3% of transactions labeled as laundering in this dataset.
- Adding currency features raised test PR AUC from about 0.0187 to 0.0205.
  Currency added a modest signal, and the results reflect synthetic data.

## Data sources

- [IBM Research Transactions for Anti-Money Laundering (AML)](https://www.kaggle.com/datasets/ealtman2019/ibm-transactions-for-anti-money-laundering-aml)
  — use `HI-Large_Trans.csv`.
- [U.S. Treasury Reporting Rates of Exchange](https://fiscaldata.treasury.gov/datasets/treasury-reporting-rates-exchange/treasury-reporting-rates-of-exchange/)
  — the notebook expects `Exchange_Rate.csv`.

## How to run

1. Open the notebook on a Google Cloud Dataproc cluster with a PySpark kernel.
   The project was run with Spark 3.5.3.
2. Put both CSVs in `gs://<your-bucket>/aml/raw/`. Use a bucket you can
   read from and write to.
3. Check the bucket and paths in the first setup cell, then run the notebook
   from top to bottom. The notebook writes intermediate files to Cloud Storage.
   You can also read the saved results directly on GitHub without running it.

## My contribution

I reviewed the hourly and exchange-rate volatility analyses and explored an ACH-only comparison to check whether the timing pattern held within a single payment format. I also worked through the Dataproc setup for running the notebook from a separate cluster.

## Contributors

- Abhi Jindal
- Bill Odiase
- Daaksha Arun
- Jason Nguyen
- Junqi Fang

See the final notebook for full references and the generative AI disclosure.
