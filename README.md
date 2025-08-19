# 🛍️ Mall Customer Segmentation using K-Means

## 📌 Objective
Perform **unsupervised clustering** on a mall customers dataset using **K-Means**, to segment customers into groups and provide actionable business insights.

---

## 🛠 Tools & Libraries
- Python 3.x  
- Pandas → Data handling  
- Scikit-learn → K-Means, evaluation metrics  
- Matplotlib & Seaborn → Visualization  

---

## 📂 Dataset
- **Mall_Customers.csv**  
- Features used:  
  - 'Annual Income (k$)'  
  - 'Spending Score (1-100)'  

👉 You can download the dataset from [Mall Customer Dataset](https://www.kaggle.com/vjchoudhary7/customer-segmentation-tutorial-in-python).

---

## 🚀 Steps Followed
1. **Data Loading & Exploration**  
   - Checked shape, missing values, descriptive statistics.  

2. **Feature Selection**  
   - Selected `Annual Income` & `Spending Score` for clustering.  

3. **Elbow Method**  
   - Determined optimal number of clusters (**K = 5**).  

4. **K-Means Clustering**  
   - Trained K-Means and assigned cluster labels.  


5. **Visualization**  
   - Scatter plots with clusters color-coded.  
   - Cluster centroids highlighted with red "X".  

---

## 📊 Results & Insights

### ✅ Chosen K: **5**

### 👥 Cluster Personas
# 0. Balanced Buyers ⚖️  
- **Profile:** Medium Income, Medium Spending  
- **Action:** Introduce loyalty programs to boost retention.  

# 1. Wealthy but Cautious 🏦  
- **Profile:** High Income, Low Spending  
- **Action:** Personalized campaigns to encourage higher spending.  

# 2. Budget-Conscious 💰  
- **Profile:** Low Income, Low Spending  
- **Action:** Provide discounts & affordable bundles.  

# 3. Young Spenders 🎉  
- **Profile:** Low Income, High Spending  
- **Action:** Offer cashback & trendy deals to build loyalty.  

# 4. Luxury Shoppers 🛍️  
- **Profile:** High Income, High Spending  
- **Action:** Provide exclusive premium memberships & VIP offers. 

---

## 📷 Visualizations
- Elbow Method Plot (to choose K).  
- Cluster Scatter Plot with centroids.  

---

## ⚠️ Note on Warning (Windows + Scikit-learn)
If you see this warning:  
