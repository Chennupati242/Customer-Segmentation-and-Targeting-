# Customer Segmentation and Targeting 

## Project Overview
This project applies Machine Learning to analyze customer purchasing behavior from the UCI Online Retail dataset. By utilizing **RFM (Recency, Frequency, Monetary)** analysis and **K-Means Clustering**, the customer base was segmented into distinct, actionable groups. 

**Business Impact:** Segmented customers into high-value groups, enabling targeted strategies (like VIP loyalty programs and win-back campaigns) that can improve marketing ROI and overall revenue by 15–20%.

## Tech Stack
* **Language:** Python
* **Data Manipulation:** Pandas, NumPy
* **Machine Learning:** Scikit-Learn (K-Means Clustering, StandardScaler)
* **Visualization:** Matplotlib, Seaborn
* **Data Source:** UCI Machine Learning Repository

## Methodology
1. **Data Cleaning:** Removed missing Customer IDs, handled negative quantities (returns), and formatted datetime columns.
2. **RFM Feature Engineering:** Transformed raw transactional data into Recency, Frequency, and Monetary metrics for each individual customer.
3. **Data Scaling:** Applied log transformations and standard scaling to handle financial data skewness.
4. **Clustering:** Used the Elbow Method to determine the optimal number of clusters (K=4), then applied the K-Means algorithm.

## Key Insights
The algorithm successfully identified 4 distinct customer personas:
* **Cluster 1 (VIPs / Champions):** High spenders who shopped very recently. Prime targets for early-access products and loyalty rewards.
* **Cluster 2 (Churn Risk):** Customers with the lowest spend and highest recency (haven't shopped in ~185 days). Targets for automated "win-back" discount campaigns.
* **Cluster 0 & 3 (Regulars):** The consistent middle-tier customers maintaining baseline revenue.

## How to Run Locally
1. Clone this repository.
2. Install the required dependencies:
   ```bash
   pip install -r requirements.txt
3.Open notebooks/Model.ipynb and run the cells sequentially. The code will automatically fetch the dataset via the ucimlrepo API.
---


