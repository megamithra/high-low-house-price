# 🏠 House Price Clustering Dashboard

An interactive data analysis and machine learning project that groups houses into **Low Price** and **High Price** categories using K-Means clustering.

The project uses two clustering approaches — price-based clustering and multi-feature clustering — and presents the results through an interactive Streamlit dashboard.

## 🚀 Project Overview

This project applies unsupervised machine learning to housing data to identify different property price segments.

It includes a Jupyter Notebook for data preprocessing, feature scaling, clustering and analysis, along with a Streamlit dashboard for exploring the clustering results.

## ✨ Features

- K-Means clustering for house price segmentation.
- Price-only clustering approach.
- Multi-feature clustering using property characteristics.
- StandardScaler for feature scaling.
- Silhouette Score for clustering evaluation.
- PCA-based clustering visualization in the notebook.
- Interactive Streamlit dashboard.
- City and price-range filters.
- Low-price and high-price property comparison.
- Interactive charts using Plotly.
- Filtered dataset display and CSV download.

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Streamlit
- Plotly
- Matplotlib
- Seaborn
- Jupyter Notebook

## 📂 Project Structure

```text
high-low-house-price/
│
├── app.py
├── high price.ipynb
├── data.csv
├── house_price_clusters_output.csv
├── requirements.txt
├── README.md
│
└── Screenshot files
```

## ⚙️ Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/megamithra/high-low-house-price.git
```

### 2. Navigate to the project folder

```bash
cd high-low-house-price
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the Streamlit dashboard

```bash
streamlit run app.py
```

The dashboard will open in your browser.

## 📊 Dashboard Visualizations

The dashboard provides:

- Price distribution by cluster.
- Low-price and high-price proportion.
- Price range comparison using box plots.
- House price versus living area scatter plot.
- Average bedrooms, bathrooms and living area.
- Top 10 cities by price-tier composition.
- Filtered housing data with CSV download.

## 📁 Dataset

The repository contains:

- `data.csv` — Housing dataset used for analysis.
- `house_price_clusters_output.csv` — Dataset containing the clustering results used by the dashboard.

## 🧠 Machine Learning Approach

The project uses **K-Means Clustering**, an unsupervised machine learning algorithm.

Two approaches are implemented:

1. **Price-Based Clustering:** Groups properties based on their price.
2. **Multi-Feature Clustering:** Uses price and property-related features to identify different housing segments.

StandardScaler is used for feature scaling. Silhouette Score and PCA are included in the notebook for clustering evaluation and visualization.

## 📸 Project Screenshots

### 1. Dashboard Overview
![Dashboard Overview](dashboard-overview.png)

### 2. Price Distribution
![Price Distribution](price-distribution.png)

### 3. Cluster Comparison
![Cluster Comparison](cluster-comparison.png)

### 4. City-wise Analysis
![City-wise Analysis](city-wise-analysis.png)

### 5. Filtered House Data
![Filtered House Data](filtered-house-data.png)
## 👩‍💻 Author

**Megamithra**

GitHub: https://github.com/megamithra

---

⭐ If you find this project useful, consider giving the repository a star!
