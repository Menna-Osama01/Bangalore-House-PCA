# Bangalore House Data Analysis 🏠📊

This project performs **Principal Component Analysis (PCA)** on the Bangalore Housing Dataset to analyze the variance in numerical features and visualize the data in 2D and 3D.

---

## **Project Overview**

The project includes:

1. **Data Cleaning**
   - Removing duplicate rows
   - Handling missing values
   - Standardizing and encoding categorical columns
   - Removing outliers using the IQR method

2. **Feature Engineering**
   - Extracting BHK from size
   - Converting `total_sqft` to numeric values
   - Label encoding categorical columns (`area_type`, `location`, `availability`)

3. **Data Preprocessing**
   - Standardizing numeric features using `StandardScaler`
   - Centering features by subtracting the mean

4. **PCA Analysis**
   - Calculating covariance matrix
   - Computing eigenvalues and eigenvectors
   - Selecting top 3 principal components
   - Calculating explained variance ratio
   - Projecting data onto principal components

5. **Visualization**
   - 2D scatter plot (PC1 vs PC2)
   - 3D scatter plot (PC1 vs PC2 vs PC3)

---

## **Dataset**

- File: `Bangalore house data.csv`
- Columns include:
  - `area_type`, `availability`, `location`, `size`, `total_sqft`, `bath`, `balcony`, `price`

---

## **Dependencies**

Install the required Python libraries:

```bash
pip install pandas numpy matplotlib scikit-learn

How to Run the Project

Place Bangalore house data.csv in the project folder.

Run the Python script or Jupyter Notebook.

The script will:

Clean the dataset

Encode categorical features

Scale numeric features

Perform PCA

Visualize the first 3 principal components in 2D and 3D

Key Outputs

X_scaled – standardized numeric feature matrix

X_pca – projected data on top 3 principal components

Variance ratio of each principal component

Scatter plots for data visualization

Usage Example

# Standardize numeric features
scaler = StandardScaler()
X_scaled = scaler.fit_transform(df.drop(columns=['price']).values)

# PCA calculation
cov_matrix = np.cov(X_scaled.T)
eigenvalues, eigenvectors = np.linalg.eigh(cov_matrix)
# Sort eigenvectors
idx = np.argsort(eigenvalues)[::-1]
top_eigenvectors = eigenvectors[:, idx[:3]]
X_pca = np.dot(X_scaled, top_eigenvectors)

# 2D scatter plot
plt.scatter(X_pca[:,0], X_pca[:,1])
plt.show()
