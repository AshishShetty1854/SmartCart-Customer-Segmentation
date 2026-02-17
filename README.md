# 🛒 SmartCart – Intelligent Customer Segmentation System

SmartCart is a Machine Learning-based system that segments customers into meaningful groups using **Unsupervised Learning (Clustering)** based on their demographics, purchasing behaviour, and engagement patterns.

This project demonstrates a complete **end-to-end ML workflow**, from data exploration to clustering analysis and business insight generation.

---

## 📌 Problem Statement

SmartCart is a growing e-commerce platform serving customers across multiple countries.  
The company collected extensive customer data consisting of **2240 customer records and 22 attributes**, including demographics, transaction behaviour, and website activity.

Currently, SmartCart uses **generic marketing strategies for all customers**, which leads to:

* Inefficient marketing spend  
* Missed opportunities to retain high-value customers  
* Poor identification of churn-prone users  
* Lack of understanding of behavioural differences  

To solve this, SmartCart builds an **intelligent customer segmentation system** using unsupervised machine learning to group customers into meaningful clusters.

---

## 🎯 Objective

Build a clustering model that can:

✔ Analyze customer demographics and spending behaviour  
✔ Detect hidden behavioural patterns  
✔ Automatically segment customers into clusters  
✔ Support personalised marketing and retention strategies  
✔ Enable data-driven business decision-making  

---

## 📊 Dataset Overview

Each row represents a customer with attributes describing their profile and activity.

### Customer Demographics

* Year_Birth – Year of birth  
* Education – Education level  
* Marital_Status – Marital status  
* Income – Annual household income  
* Kidhome – Number of young children  
* Teenhome – Number of teenagers  
* Dt_Customer – Enrollment date  

### Spending Behaviour

* MntWines – Spending on wines  
* MntFruits – Spending on fruits  
* MntMeatProducts – Spending on meat products  
* MntFishProducts – Spending on fish products  
* MntSweetProducts – Spending on sweets  
* MntGoldProds – Spending on gold products  

### Purchase Behaviour

* NumDealsPurchases – Purchases made using discounts  
* NumWebPurchases – Online purchases  
* NumCatalogPurchases – Catalog purchases  
* NumStorePurchases – In-store purchases  
* NumWebVisitsMonth – Monthly website visits  

### Customer Engagement Indicators

* Recency – Days since last purchase  
* Complain – Complaint flag (1 = Yes, 0 = No)

---

## ⚙️ Machine Learning Workflow

### 🔹 1. Data Cleaning & Preprocessing

* Handling missing values  
* Converting date features into numerical format  
* Removing inconsistencies and duplicates  
* Feature scaling using `StandardScaler`

---

### 🔹 2. Exploratory Data Analysis (EDA)

EDA was performed to understand:

* Spending distribution across categories  
* Income vs purchasing behaviour  
* Customer engagement patterns  
* Feature correlations  
* Identification of outliers

---

### 🔹 3. Feature Engineering

Created meaningful derived features such as:

* Customer Age (from Year_Birth)  
* Customer Tenure (from Dt_Customer)  
* Total Spending across categories  
* Family Size using Kidhome & Teenhome  

These features improved clustering performance.

---

### 🔹 4. Model Development – Clustering

Implemented **K-Means Clustering** to segment customers.

Cluster optimization performed using:

* Elbow Method (WCSS)
* Silhouette Score

Implemented **Agglomerative Clustering | Hierarchical clustering that builds clusters bottom-up** to improve segmentation of customers.

---

### 🔹 5. Model Evaluation

Both clustering approaches were evaluated and compared based on:

* Silhouette Score to measure cluster separation
* Cohesion and distance between clusters
* Interpretability of the formed customer groups
* Business relevance of segmentation outcomes

This comparison ensured that the selected clustering approach produced meaningful and actionable customer segments.

---

### 🔹 6. Final Customer Segments

The model identified distinct behavioural groups such as:

* High-Value Loyal Customers  
* Discount-Sensitive Buyers  
* Low Engagement Users  
* Potential Churn Customers  

---

## 🛠️ Technologies Used

* Python  
* Pandas & NumPy  
* Matplotlib & Seaborn  
* Scikit-learn (K-Means & Agglomerative Clustering) 
* K-Means Clustering  
* Jupyter Notebook  

---

## 📁 Project Structure

SmartCart-Clustering-System/
│
├── smartcart.ipynb # Main implementation notebook (EDA, Feature Engineering, Clustering)
├── README.md # Project documentation
├── .gitignore # Excludes dataset and checkpoint files
└── requirements.txt # Python dependencies

---

## 🚫 Dataset Notice

The dataset is intentionally **excluded from this repository** using `.gitignore` to:

* Maintain a lightweight repository size  
* Ensure data privacy and portability  
* Allow users to use their own dataset if required  

To run the project locally:

1️⃣ Place the dataset file inside the project folder  
2️⃣ Update the dataset path in `smartcart.ipynb` if needed  

---

## ▶️ How to Run the Project

### 1️⃣ Clone the Repository

git clone <your-repository-link> cd SmartCart-Clustering-System

### 2️⃣ Install Dependencies

pip install -r requirements.txt

### 3️⃣ Launch Jupyter Notebook

Open `smartcart.ipynb` and run all cells sequentially.

---

## 📈 Output

The model generates **customer segments (clusters)** that help businesses:

* Identify high-value customers  
* Design personalized marketing campaigns  
* Improve retention strategies  
* Understand purchasing behaviour patterns  
* Detect low-engagement or churn-risk users  

---

## 💡 Key Learnings

* Practical implementation of **Unsupervised Machine Learning**
* Importance of **EDA before Feature Engineering**
* Feature scaling significantly impacts clustering performance
* Using **Elbow Method and Silhouette Score** for optimal cluster selection
* Translating analytical results into **real business insights**
* Understanding difference between partition-based and hierarchical clustering
* Applying Agglomerative Clustering for structural customer segmentation

---

## 🔮 Future Enhancements

* Deploy the model using **Streamlit dashboard**
* Experiment with **DBSCAN / Hierarchical Clustering**
* Integrate recommendation systems
* Automate periodic retraining with new customer data
* Add cluster-based marketing analytics

---

## 👤 Author

**Ashish Shetty**  
Machine Learning & Data Analytics Enthusiast  

GitHub: https://github.com/AshishShetty1854

---

## 📜 License

This project is created for academic and learning purposes.


