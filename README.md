# Online-Retail-Customer-Segmentation-
This project applies unsupervised machine learning techniques to the Online Retail dataset to identify customer purchasing patterns and perform customer segmentation.  The main objective is to understand customer behaviour using Recency, Frequency, and Monetary (RFM) analysis and explore different clustering algorithms.
Dataset

Source: UCI Machine Learning Repository – Online Retail Dataset

Original records: 541,909

Features: 8

Unique customers before cleaning: 4,372

The dataset contains transactions from a UK-based online retailer.

Technologies Used

Python

Pandas

NumPy

Matplotlib

Seaborn

Scikit-learn

SciPy

Jupyter Notebook

Project Workflow

1. Data Understanding

Dataset exploration

Statistical analysis

Missing value identification

Duplicate transaction analysis

Identification of cancelled transactions

2. Data Cleaning

Removed duplicate records

Handled cancelled transactions

Removed records without Customer IDs

Handled invalid quantities and prices

Created TotalAmount feature

3. Exploratory Data Analysis

Customer purchasing behaviour

Transaction analysis

Product and revenue analysis

Outlier investigation

4. RFM Analysis

Calculated three customer-level metrics:

Recency: How recently a customer purchased.

Frequency: How frequently a customer purchased.

Monetary: How much a customer spent.

Applied log transformation and StandardScaler to prepare features for distance-based clustering.

5. K-Means Clustering

Elbow method

Silhouette score

Cluster evaluation

Customer segment profiling

Selected K=4 as a candidate based on business interpretability.

6. Hierarchical Clustering

Agglomerative clustering

Ward linkage

Dendrogram analysis

7. DBSCAN Clustering

K-distance analysis

Epsilon and minimum samples tuning

Noise detection

Customer cluster profiling

Key Findings

K-Means

Identified four candidate customer segments:

Champions

Inactive / At-risk Customers

Regular Customers

Recent / Occasional Customers

DBSCAN

The selected configuration was:

Epsilon: 0.6

Minimum Samples: 5

Number of clusters: 2

Noise points: 36

Silhouette score: 0.574

DBSCAN identified a small group of unusual purchasing patterns and a separate group of highly frequent, high-value customers.

Project Status

In progress. Further work includes PCA, dimensionality reduction, comparison of clustering algorithms, and final customer segmentation insights.

How to Run

Clone this repository.

Install the required dependencies.

Download the dataset from the UCI Machine Learning Repository.

Place the dataset in the appropriate data directory.

Open the Jupyter Notebook and run the cells.

pip install -r requirements.txt
jupyter notebook
