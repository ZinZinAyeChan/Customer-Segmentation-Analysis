# 🛒 Supermarket Customer Segmentation — Unsupervised ML in Python

A customer segmentation analysis built in Python for a supermarket chain, developed as part of BUSA3020 Advanced Analytics at Macquarie University. The project applies unsupervised machine learning to identify distinct customer groups from loyalty card data, delivering actionable marketing recommendations for each segment.

---

## 📋 Project Overview

Using a dataset of 4,000 supermarket customers, this project performs exploratory data analysis and applies two clustering techniques — **K-means++** and **Agglomerative Clustering** — to uncover meaningful customer segments based on demographic and behavioural features. Results are compared across both methods and translated into targeted marketing strategies.

---

## 📊 Dataset

4,000 customer records collected via supermarket loyalty cards, with 7 features:

| Feature | Description |
|---|---|
| Gender | Male = 0, Female = 1 |
| Marital Status | Single = 0, Non-single = 1 |
| Education | Other = 0, High school = 1, University = 2, Graduate = 3 |
| Settlement Size | Small city = 0, Mid-sized = 1, Big city = 2 |
| Occupation | Unskilled = 0, Skilled = 1, Management = 2 |
| Income | Self-reported annual income (USD) |
| Age | Age in years |

**Key stats:** avg. income ~$134,354 · age skewed 30–40 · gender ~50/50 split · 68.3% skilled employees

---

## 🔍 Workflow

**1. Exploratory Data Analysis**
- Summary statistics across all 7 features
- Distribution plots: age histogram, gender/settlement/occupation pie charts
- Income boxplots by gender and settlement size

**2. Preprocessing**
- Standardised numeric variables (`Income`, `Age`) using `StandardScaler`

**3. Optimal Cluster Selection**
- Elbow Method → inertia plateaus at k=4
- Silhouette Plots for k=3, 4, 5 → highest avg. coefficient of **0.50** at k=4
- **4 clusters** selected as optimal

**4. Clustering & Profiling**

*K-means++ Results:*

| Cluster | Size | Profile |
|---|---|---|
| 0 | 1,257 | Married males, high school edu, small cities, moderate–high income |
| 1 | 976 | Older males, graduate edu, big cities, **highest income** |
| 2 | 993 | Young females, university edu, mid-sized cities, **lowest income** |
| 3 | 774 | Middle-aged non-single females, high school edu, big cities, 2nd highest income |

*Agglomerative Clustering Results:*

| Cluster | Size | Profile |
|---|---|---|
| 0 | 788 | Females, university edu, mid-sized cities, moderate–high income |
| 1 | 1,792 | Mixed gender, high school edu, mid-sized cities, low income |
| 2 | 442 | Older non-single males, graduate edu, big cities, **highest income** |
| 3 | 998 | Young single females, university edu, mid-sized cities, **lowest income** |

Both methods consistently identified the same two extremes: young, educated females with low income, and older graduate-educated males with the highest income.

---

## 💡 Marketing Recommendations (K-means++)

- **Cluster 0** — Targeted digital ads for everyday grocery convenience and special promotions
- **Cluster 1** — Premium products, personalised email campaigns, luxury brand collaborations
- **Cluster 2** — Health/sustainability content, product bundles, social media influencer marketing
- **Cluster 3** — Personalised loyalty discounts, freshness/variety messaging, community events

---

## 🛠️ Built With

- Python 3.11
- `pandas` — data loading and EDA
- `matplotlib` / `seaborn` — visualisation
- `scikit-learn` — StandardScaler, KMeans, AgglomerativeClustering, silhouette_score
- Jupyter Notebook

---

## 📁 Project Structure

```
BUSA3020_Assignment2.ipynb                    # Full notebook with code and charts
BUSA3020_Assignment2_Report.pdf               # Written report with analysis and recommendations
data/
  └── assignment_dataset.csv                  # Supermarket loyalty card dataset (4,000 customers)
  └── data_legend.csv                         # Data dictionary — variable definitions, types and value ranges
```

---

## 🧠 Concepts Demonstrated

- Exploratory data analysis (EDA) and visualisation
- Feature standardisation
- Elbow Method for optimal k selection
- Silhouette analysis
- K-means++ clustering
- Agglomerative (hierarchical) clustering
- Cluster profiling and interpretation
- Business-facing insight communication
