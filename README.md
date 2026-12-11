# Laundering the Arbitrage Way: Currency Timing in Illicit Transactions

Boston University · QST843 Big Data Analytics for Business · Team 7 · Fall 2026

[Open the final notebook and saved results](QST7-Laundering-the-Arbitrage-Way-Currency-Timing-in-Illicit-Transactions.ipynb)

## Project overview

When a bank’s compliance team can review only a small fraction of transfers, which ones should it look at first? We analyzed **179.7 million synthetic bank transactions** to see whether currency, timing, transaction size, and payment format could help prioritize reviews.

We used PySpark on Google Cloud Dataproc to clean the data, join Treasury exchange rates, convert amounts to USD, and save the results as Parquet for repeated analysis. We then trained Spark MLlib logistic regression models with and without payment currency, testing both on later dates at the original class balance.

**Tools:** PySpark · Spark SQL · Spark MLlib · Dataproc · Cloud Storage · Parquet

## Key findings

- **Reviewing the top 5% of model scores captured 67.9% of the laundering labels** on the held-out test sample, versus about 5% expected from random review. Precision was **1.84%**, so most flagged transfers were still ordinary.
- **Payment currency added a modest predictive signal.** Test area under the precision–recall curve (PR AUC) rose from **0.0187 to 0.0205** when currency was included.
- **ACH accounted for 88.3% of all laundering-labeled transfers**, but only **0.90% of ACH transfers** carried that label. None of the roughly **2.8 million transfers that changed currencies** were labeled laundering.

These results support using the model to rank transactions for analyst review. The model was tested on synthetic data and would need validation on real bank data before deployment.

## Data sources

- [IBM Research: Transactions for Anti-Money Laundering](https://www.kaggle.com/datasets/ealtman2019/ibm-transactions-for-anti-money-laundering-aml) — download and extract `HI-Large_Trans.csv` (about 16 GB).
- [U.S. Treasury: Treasury Reporting Rates of Exchange](https://fiscaldata.treasury.gov/datasets/treasury-reporting-rates-exchange/treasury-reporting-rates-of-exchange/) — export `Exchange_Rate.csv` with these columns in order: **Record Date**, **Country – Currency Description**, **Exchange Rate**, and **Effective Date**. Use `M/D/YYYY` for dates.

## How to run

You can review the notebook’s saved outputs on GitHub without a cluster. To reproduce the results:

1. **Set up Dataproc.** Open the notebook in Jupyter with a PySpark kernel. We ran it with Spark 3.5.3 on a three-worker cluster. The notebook needs read and write access to your Cloud Storage bucket.
2. **Upload both CSVs** from the directory where you downloaded them:

   ```bash
   BUCKET="your-bucket-name"
   gcloud storage cp HI-Large_Trans.csv Exchange_Rate.csv "gs://${BUCKET}/aml/raw/"
   gcloud storage ls "gs://${BUCKET}/aml/raw/"
   ```

3. **Check the setup cell.** The notebook defaults to the cluster’s configured bucket. If you uploaded the CSVs to another bucket, set `bucket` to that bucket’s name in the first setup cell.
4. **Run the notebook from top to bottom.** The first run writes Parquet tables under `aml/clean/`. Later runs reuse completed tables. The final cell saves the fitted model under `aml/models/laundering_lr/`.

## My contributions — Jason Nguyen

- **Exploratory data analysis:** I proposed questions about currency use and transaction timing, reviewed the hourly and exchange-rate volatility analyses, and explored whether the timing pattern held when we compared only ACH transfers.
- **Machine learning:** I helped develop and evaluate the Spark MLlib logistic regression models, including the comparison with and without currency and the trade-off between precision and recall at different review budgets.
- **Reproducibility:** I worked through the Dataproc configuration and Cloud Storage paths needed to run the notebook on a separate cluster.

## Project contributors

- Abhi Jindal
- Bill Odiase
- Daaksha Arun
- Jason Nguyen
- Junqi Fang

## References and AI disclosure

The final notebook contains the full references, followed by our team’s generative AI disclosure. ChatGPT also helped revise this README and organize the run instructions.
