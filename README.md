# SmartCart Customer Segmentation

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/iamZaheer01/SmartCart-Customer-Segmentation/blob/main/SmartCart_Clustering.ipynb)

Groups 2,240 e-commerce customers by how they buy, using unsupervised machine learning, so that marketing and retention can be tailored to each group.

## Results

K-Means found three segments:

| Segment | Customers | Share of spend | Average spend | Behaviour |
|---|---|---|---|---|
| **Premium Shoppers** | 29% | 59% | 1,243 | High income, rarely use deals, buy through catalogues and stores |
| **Deal-Seeking Families** | 32% | 37% | 701 | Usually have children at home, use the most discounts, buy the most online |
| **Low-Spend Browsers** | 40% | 5% | 70 | Visit the website often but rarely buy |

Percentages are rounded and based on 2,058 unique customers.

![Segment profiles](images/segment_profiles.png)

**Where to start:** 239 Premium Shoppers have not bought anything for 60 or more days. They are 12% of customers but 24% of all spend.

## Approach

1. **Clean:** removed 182 duplicate records before fitting, and set impossible ages and one income of 666,666 to missing.
2. **Choose features:** total spend, purchases by channel (deals, web, catalogue, store) and website visits, log-transformed and standardised. Income, age and family details were kept for describing the segments.
3. **Choose the number of clusters:** compared 2 to 8 using the elbow, silhouette, Davies-Bouldin, Calinski-Harabasz and a resampling stability test.
4. **Compare algorithms:** K-Means, Agglomerative, Gaussian Mixture and DBSCAN.
5. **Check:** campaign response was left out of the clustering, yet it differs clearly between segments (23%, 16% and 9%).

| Algorithm (3 clusters) | Silhouette | Davies-Bouldin (lower is better) |
|---|---|---|
| **K-Means** | **0.381** | **1.060** |
| Agglomerative (Ward) | 0.367 | 1.079 |
| Gaussian Mixture | 0.273 | 1.534 |

Two clusters score slightly higher (0.412) but only split customers into high and low spenders. Three are just as stable when the data is resampled (0.98 out of 1) and reveal the deal-driven group.

![Choosing the number of clusters](images/choosing_k.png)

![Segments in two dimensions](images/segments_pca.png)

## Files

- `SmartCart_Clustering.ipynb`: full analysis, with a function that assigns new customers to a segment
- `smartcart_customers.csv`: dataset (2,240 rows, 22 columns)
- `customer_segments.csv`: segment and win-back flag for every customer ID, including the duplicate records

## Limitations

- The segments overlap (a silhouette of 0.38 is moderate), so customers near a boundary could fit either group.
- Preprocessing matters: skipping the log step gives similar but not identical groups.
- The data covers 2012 to 2014 and should be refreshed before real use.
- There is no churn label, so the win-back list is a simple rule, not a churn prediction.
- The brief does not define `Response`. It is assumed to mean the customer accepted a campaign offer.

## How to run

**In the browser:** click the **Open in Colab** button at the top, then choose **Runtime → Run all**. The dataset loads automatically. Colab uses its own library versions, so results may differ slightly.

**On your computer** (tested with Python 3.13):

```bash
pip install -r requirements.txt
jupyter notebook SmartCart_Clustering.ipynb
```

## Tools

Python, pandas, scikit-learn, Matplotlib, Seaborn

## License

The MIT license covers the code and write-up only. The dataset was provided as course material.
