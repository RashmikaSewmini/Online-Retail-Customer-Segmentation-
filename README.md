# Online Retail Customer Segmentation Using Unsupervised Machine Learning

## Project Overview

This project explores customer purchasing behaviour in an online retail
business using **RFM analysis** and unsupervised machine learning. The
goal is to identify groups of customers with similar purchasing patterns
and investigate unusual customer behaviour.

The project uses the UCI Online Retail dataset and explores three
clustering approaches:

-   K-Means clustering
-   Hierarchical (Agglomerative) clustering
-   DBSCAN

> **Project status:** In progress. PCA and further model comparison are
> planned.

## Dataset

-   **Source:** [UCI Machine Learning Repository -- Online
    Retail](https://archive.ics.uci.edu/dataset/352/online+retail)
-   **Original records:** 541,909
-   **Original features:** 8
-   **Unique customers before cleaning:** 4,372

The dataset contains transactions from a UK-based online retailer
between December 2010 and December 2011.

Download the dataset from the UCI link above. Do not commit the original
dataset to this repository unless you have checked its size and the
dataset's usage terms.

## Technologies and Libraries

-   Python
-   Jupyter Notebook
-   Pandas
-   NumPy
-   Matplotlib
-   Seaborn
-   Scikit-learn
-   SciPy
-   OpenPyXL

## Project Workflow

### 1. Data Understanding

-   Loaded and inspected the dataset.
-   Examined dimensions, data types, and descriptive statistics.
-   Identified unique customers, invoices, and products.
-   Investigated cancelled invoices, negative quantities, invalid
    prices, missing values, and duplicate records.

### 2. Data Cleaning

The cleaning workflow included:

-   Removing exact duplicate rows.
-   Separating cancelled invoices.
-   Excluding transactions without a Customer ID from customer-level
    analysis.
-   Excluding non-positive quantities and prices.
-   Creating a `TotalAmount` feature using `Quantity × UnitPrice`.
-   Investigating unusual quantities, prices, and special stock codes
    rather than automatically treating every unusual record as an error.

For the merchandise-focused RFM analysis, postage and bank-charge stock
codes were excluded. The `M` (Manual) stock code was retained pending
further investigation.

### 3. Exploratory Data Analysis

Explored transaction and customer-level patterns, including:

-   Purchase quantities and unit prices.
-   Transaction values.
-   Customer purchasing behaviour.
-   Unusually large purchases and potential outliers.

### 4. RFM Analysis

Customer behaviour was summarized using three metrics:

-   **Recency:** Number of days since the customer's most recent
    purchase.
-   **Frequency:** Number of unique invoices associated with the
    customer.
-   **Monetary:** Total transaction value associated with the customer.

The RFM features were log-transformed using `log1p` and standardized
with `StandardScaler` before distance-based clustering.

### 5. K-Means Clustering

The K-Means experiments included:

-   Testing different values of K.
-   Using the elbow method and inertia.
-   Evaluating silhouette scores.
-   Comparing cluster profiles using RFM statistics.

**K = 4** was selected as a candidate because it provided interpretable
customer segments, although K = 2 had the highest silhouette score among
the tested values. The elbow was not sharply defined, so the choice was
treated as a business-oriented decision rather than a definitive
mathematical optimum.

The four candidate segments were interpreted as:

-   Champions
-   Inactive / At-risk Customers
-   Regular Customers
-   Recent / Occasional Customers

### 6. Hierarchical Clustering

The hierarchical clustering study covers:

-   Agglomerative clustering.
-   Linkage methods, including Ward linkage.
-   Dendrogram interpretation.
-   Cutting the hierarchy to obtain a selected number of clusters.

The practical analysis and comparison are still to be completed.

### 7. DBSCAN

DBSCAN was used to investigate density-based customer groups and unusual
observations.

The work included:

-   Understanding `eps` and `min_samples`.
-   Using a k-distance graph to help choose `eps`.
-   Comparing parameter combinations using silhouette scores.
-   Measuring the number and percentage of noise points.
-   Profiling the resulting customer groups.

A tested configuration of `eps = 0.6` and `min_samples = 5` produced:

-   **Clusters:** 2
-   **Noise points:** 36
-   **Noise percentage:** 0.83%
-   **Silhouette score:** 0.574

The two clusters contained 4,294 and 7 customers respectively. The 36
noise points showed unusual purchasing patterns relative to the density
structure. Noise points are not automatically errors; they may represent
genuine unusual or wholesale purchasing behaviour.

## Current Findings

-   K-Means produced four candidate segments that were more detailed and
    easier to use for business-oriented customer segmentation.
-   DBSCAN identified a large main customer group, a small
    high-frequency/high-value group, and a small set of noise
    observations.
-   DBSCAN's silhouette score was higher for the selected configuration,
    but silhouette alone does not establish that it is the best business
    segmentation.
-   The clustering methods serve different purposes and should be
    compared using both statistical measures and business
    interpretability.

## Repository Structure

``` text
online-retail-customer-segmentation/
├── data/
│   └── README.md
├── notebooks/
│   └── online_retail_customer_segmentation.ipynb
├── images/
├── src/
│   └── README.md
├── README.md
├── requirements.txt
└── .gitignore
```

Update the notebook filename and folders if your actual repository uses
a different structure.

## Installation and Usage

1.  Clone this repository:

    ``` bash
    git clone https://github.com/YOUR_USERNAME/online-retail-customer-segmentation.git
    cd online-retail-customer-segmentation
    ```

2.  (Recommended) Create and activate a virtual environment:

    ``` bash
    python -m venv .venv
    ```

    Windows PowerShell:

    ``` powershell
    .venv\Scripts\Activate.ps1
    ```

3.  Install dependencies:

    ``` bash
    pip install -r requirements.txt
    ```

4.  Download the Online Retail dataset from the [UCI dataset
    page](https://archive.ics.uci.edu/dataset/352/online+retail).

5.  Place the downloaded Excel file in the `data/` directory and update
    the notebook's file path if necessary.

6.  Start Jupyter:

    ``` bash
    jupyter notebook
    ```

7.  Open the notebook in the `notebooks/` directory and run the cells in
    order.

## Requirements

A starter `requirements.txt` can contain:

``` text
numpy
pandas
matplotlib
seaborn
scikit-learn
scipy
openpyxl
jupyter
```

## Planned Work

-   Complete and evaluate the hierarchical clustering practical.
-   Study Principal Component Analysis (PCA).
-   Compare clustering methods using appropriate evaluation measures.
-   Refine customer segment interpretations.
-   Improve the notebook, visualizations, and project documentation.

## Author

Computer Engineering Graduate \| Aspiring Data Scientist / AI-ML
Engineer
