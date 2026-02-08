# 🏠 Housing Data Clustering using K-Means

This project applies **K-Means clustering** on the **California Housing dataset** using `scikit-learn` to discover natural groupings in housing data based on socio-economic and geographic features.

The goal is to segment housing regions into clusters without using the target variable, demonstrating **unsupervised learning** techniques.

---

## 📂 Dataset Information

- **Source**: Scikit-learn (`fetch_california_housing`)
- **Rows**: ~20,000
- **Features**:
  - MedInc
  - HouseAge
  - AveRooms
  - AveBedrms
  - Population
  - AveOccup
  - Latitude
  - Longitude
- **Target (Dropped)**: `MedHouseVal`

> Since K-Means is an unsupervised algorithm, the target variable is excluded.

---

## ⚙️ Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn

---

## 🔁 Project Workflow

1. **Load Dataset**
2. **Drop Target Column**
3. **Feature Scaling using StandardScaler**
4. **Elbow Method** to find optimal number of clusters
5. **Apply K-Means Clustering**
6. **Cluster Distribution Analysis**
7. **Cluster Center Interpretation**
8. **PCA for 2D Visualization**
9. **Export Clustered Dataset**

---

## 📉 Elbow Method

The Elbow Method is used to determine the optimal number of clusters by plotting **inertia vs K**.  
From the plot, **K = 4** was chosen as a balanced clustering solution.

---

## 📊 K-Means Clustering

- **Algorithm**: K-Means
- **Number of Clusters**: 4
- **Initialization**: k-means++
- **Scaling**: StandardScaler applied before clustering

Each data point is assigned a cluster label, which is appended to the dataset.

---

## 📈 PCA Visualization

To visualize high-dimensional data:
- **PCA (2 components)** is applied
- Clusters are plotted in a 2D space
- Helps in visual interpretation of cluster separation

---

## 📌 Cluster Insights

Each cluster represents housing regions with similar characteristics such as:
- Income levels
- Population density
- Room availability
- Geographic location

This makes the model useful for **market segmentation**, **urban planning**, and **real estate analysis**.

---

## 💾 Output

- `housing_kmeans_clusters.csv`
  - Original features
  - Cluster labels
  - PCA components

---

## 🚀 How to Run

```bash
pip install -r requirements.txt
jupyter notebook
```
📚 Learning Outcome

Understanding of unsupervised learning

Feature scaling importance in K-Means

Cluster interpretation

PCA visualization techniques

🧠 Author

Devendra Kushwah
🔗 LinkedIn & GitHub (as shared)

⭐ Future Improvements

Silhouette Score analysis

DBSCAN / Hierarchical Clustering comparison

Interactive visualizations
