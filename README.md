# 🛍️ Customer Segmentation using K-Means Clustering

![Python](https://img.shields.io/badge/Python-3.11-blue?style=for-the-badge&logo=python)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-KMeans-orange?style=for-the-badge&logo=scikitlearn)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-black?style=for-the-badge&logo=pandas)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-green?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)

---

## 📖 Project Overview

Customer segmentation is a powerful marketing strategy that groups customers based on similar purchasing behavior. This project applies the **K-Means Clustering** algorithm to identify distinct customer groups using their **Annual Income** and **Spending Score**.

The insights generated from this segmentation can help businesses:

- 🎯 Design personalized marketing campaigns
- 💰 Improve customer retention
- 📈 Increase sales and revenue
- 🛒 Better understand customer behavior

---

## 🎯 Objective

The primary objective of this project is to:

- Analyze customer data
- Determine the optimal number of customer segments using the **Elbow Method**
- Apply the **K-Means Clustering** algorithm
- Visualize the resulting customer groups
- Generate meaningful business insights

---

## 📂 Dataset

**Dataset:** Mall Customers Dataset

The dataset contains **200 customer records** with the following attributes:

| Feature | Description |
|----------|-------------|
| CustomerID | Unique customer identifier |
| Genre | Customer gender |
| Age | Customer age |
| Annual Income (k$) | Annual income in thousand dollars |
| Spending Score (1-100) | Score assigned based on purchasing behavior |

For clustering, the following features were used:

- **Annual Income (k$)**
- **Spending Score (1-100)**

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook

---

## 📁 Project Structure

```text
Customer-Segmentation-KMeans/
│
├── dataset/
│   └── Mall_Customers.csv
│
├── images/
│   ├── elbow_method.png
│   └── customer_clusters.png
│
├── customer_segmentation.ipynb
├── customer_segmentation.py
├── clustered_customers.csv
├── requirements.txt
├── README.md
├── LICENSE
└── .gitignore
```

---

## ⚙️ Workflow

### 1️⃣ Data Collection

- Load the Mall Customers dataset
- Explore the dataset
- Check for missing values and duplicates

### 2️⃣ Feature Selection

Select:

- Annual Income (k$)
- Spending Score (1-100)

### 3️⃣ Determine Optimal Clusters

Use the **Elbow Method** to identify the ideal value of **K**.

### 4️⃣ Train the Model

Train the **K-Means Clustering** model using the selected features.

### 5️⃣ Customer Segmentation

Assign each customer to a cluster.

### 6️⃣ Visualization

Visualize customer clusters and cluster centroids.

---

# 📊 Elbow Method

The Elbow Method was used to determine the optimal number of clusters.

<p align="center">
<img src="images/elbow_method.png" width="650">
</p>

The graph indicates that **K = 5** provides the optimal balance between minimizing WCSS and avoiding unnecessary clusters.

---

# 📈 Customer Segmentation

The trained K-Means model successfully segmented customers into **5 distinct groups**.

<p align="center">
<img src="images/customer_clusters.png" width="700">
</p>

Each color represents a unique customer segment, while the red **X** markers indicate the cluster centroids.

---

## 📌 Results

✔ Successfully identified **5 customer segments**

✔ Implemented the **Elbow Method**

✔ Applied **K-Means Clustering**

✔ Visualized customer groups

✔ Exported the clustered dataset

---

## 💡 Business Applications

This project can be applied in:

- Customer Relationship Management (CRM)
- Retail Analytics
- E-commerce Recommendation Systems
- Targeted Marketing Campaigns
- Customer Lifetime Value Analysis
- Market Basket Analysis

---

## 🚀 Future Improvements

- Include Age and Gender as additional features
- Apply Hierarchical Clustering
- Compare with DBSCAN clustering
- Perform cluster profiling
- Build an interactive Streamlit dashboard
- Deploy the project as a web application

---

## ▶️ Installation

Clone the repository

```bash
git clone https://github.com/your-username/Customer-Segmentation-KMeans.git
```

Move into the project directory

```bash
cd Customer-Segmentation-KMeans
```

Create a virtual environment

```bash
python -m venv venv
```

Activate the virtual environment

### Windows

```bash
venv\Scripts\activate
```

Install dependencies

```bash
pip install -r requirements.txt
```

Run the notebook

```bash
jupyter notebook
```

---

## 📦 Requirements

```text
pandas
numpy
matplotlib
scikit-learn
```

---

## 👩‍💻 Author

**Hansika Indukuri**

Machine Learning Intern

GitHub: https://github.com/hansika-eng

LinkedIn: https://www.linkedin.com/in/hansika-indukuri/

---

## ⭐ If you found this project useful, consider giving it a star!
