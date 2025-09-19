# 🛍️ Customer Segmentation using K-Means

Segment mall customers into distinct groups based on **Annual Income** and **Spending Score** using **K-Means Clustering**.  

---

## 🚀 Project Overview
This project identifies different types of customers in a mall to help businesses tailor marketing strategies.  
Using **K-Means clustering**, we can group customers into clusters like low-spending, high-income, or loyal customers.  

---

## 🗂 Dataset
- **Source:** [Mall Customer Dataset (Kaggle)](https://www.kaggle.com/datasets/amisha0528/mall-customers-dataset)  
- **Columns:**
  - `CustomerID` → Unique ID of customer  
  - `Gender` → Male/Female  
  - `Age` → Age of customer  
  - `Annual Income (k$)` → Annual income in thousands  
  - `Spending Score (1-100)` → Mall spending score  

---

## 🔧 What This Project Does
1. Uploads and reads the dataset in **Google Colab**.  
2. Visualizes **Annual Income** and **Spending Score** distributions.  
3. Scales numerical features for clustering.  
4. Uses the **Elbow Method** to find the optimal number of clusters.  
5. Applies **K-Means clustering** to segment customers.  
6. Visualizes customer segments in a scatter plot.  
7. Displays cluster-wise **mean income and spending scores**.  

---

## 📈 Sample Visualization
- Histograms for `Annual Income` and `Spending Score`  
- Elbow curve to determine number of clusters  
- Scatter plot of customer segments colored by cluster  

---

## 🛠 Libraries Used
- Python 3.x  
- Pandas & NumPy  
- Matplotlib & Seaborn  
- Scikit-learn  

---

## 💻 How to Run
1. Open the notebook in **Google Colab**.  
2. Upload the `Mall_Customers.csv` dataset.  
3. Run all cells to generate clusters and visualize customer segments.  

---

## 👤 Author
**Muhammad Abdurrehman**  
