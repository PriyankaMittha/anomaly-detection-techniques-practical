# 🔍 Anomaly Detection Using ML (Isolation Forest, DBSCAN, LOF)

This project focuses on **detecting anomalies (outliers)** in datasets using multiple machine learning techniques. It includes practical implementation, visualization, and comparison of different anomaly detection algorithms.

---

## 📌 Topics Covered

* Anomaly Detection Basics
* Isolation Forest 🌲
* DBSCAN (Density-Based Clustering)
* Local Outlier Factor (LOF)

---

## 🎯 Project Objectives

* Identify anomalies in datasets
* Apply multiple ML-based detection techniques
* Compare results across different models
* Visualize anomalies clearly

---

## ⚙️ Techniques Implemented

### 🌲 Isolation Forest

* Detects anomalies by isolating observations
* Works well for high-dimensional data
* Efficient and widely used

---

### 📍 DBSCAN (Density-Based Spatial Clustering)

* Groups dense regions and identifies noise points
* Outliers are treated as noise
* No need to specify number of clusters

---

### 🔍 Local Outlier Factor (LOF)

* Detects anomalies based on local density deviation
* Compares density of a point with its neighbors
* Useful for detecting local anomalies

---

## 📊 Data Visualization

* Scatter plots showing anomalies
* Cluster visualization (DBSCAN)
* Outlier highlighting using different models

---

## 🛠️ Technologies Used

* Python 🐍
* Pandas & NumPy
* Matplotlib & Seaborn
* Scikit-learn

---

## 📂 Project Structure

```
├── data/
│   └── dataset.csv
├── notebooks/
│   └── anomaly_detection.ipynb
├── models/
│   ├── isolation_forest.py
│   ├── dbscan.py
│   └── lof.py
├── images/
│   └── results.png
├── README.md
└── requirements.txt
```

---

## 🚀 How to Run

1. Clone the repository:

```
git clone https://github.com/your-username/anomaly-detection-isolationforest-dbscan-lof.git
```

2. Install dependencies:

```
pip install -r requirements.txt
```

3. Run the notebook:

```
jupyter notebook
```

---

## 📈 Results

* Successfully detected anomalies using:

  * Isolation Forest
  * DBSCAN
  * Local Outlier Factor

* Visual comparison shows:

  * DBSCAN identifies noise points effectively
  * Isolation Forest works well globally
  * LOF detects local density anomalies

---

## 🔮 Future Enhancements

* Add real-world datasets (fraud detection, healthcare)
* Implement Autoencoders (Deep Learning)
* Deploy using Streamlit

---

## 🙌 Author

**Priyanka Mittha**

* GitHub: https://github.com/PriyankaMittha
* LinkedIn: https://www.linkedin.com/in/priyanka-mittha

---

## ⭐ Support

If you found this project useful, give it a ⭐ on GitHub!
