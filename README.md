# -Bank-Marketing-Subscription-Prediction---Decision-Tree
## 🔍 Project Overview

This project demonstrates a complete **machine learning workflow** using a real-world dataset. The goal is to preprocess data, handle categorical and numerical features, split the dataset, train a machine learning model, and understand common errors encountered during implementation.

---

## 📂 Dataset Description

* The dataset contains **11,162 records**
* Includes **input features (X)** and a **target variable (y)**
* Features may include numerical and categorical attributes
* The target variable is used for **supervised learning**

---

## ⚙️ Steps Performed

### 1. Data Loading

* Dataset loaded using **Pandas**
* Basic inspection done using:

  * `.head()`
  * `.info()`
  * `.describe()`

---

### 2. Feature & Target Separation

* Input features (`X`) separated from the target variable (`y`)
* Target variable checked for type (classification vs regression)

---

### 3. Feature Encoding

* Categorical columns identified using:

  ```python
  select_dtypes(include='object')
  ```
* **One-Hot Encoding** applied using `pd.get_dummies`
* Special handling added to avoid errors when no categorical columns exist

---

### 4. Train–Test Split

* Dataset split into training and testing sets
* `train_test_split` used with a fixed `random_state`
* Stratification avoided when target classes were insufficient

---

### 5. Model Training

* **Decision Tree model** used:

  * Classifier for categorical target
  * Regressor for continuous target
* Model trained using training data

---

## ❗ Errors Encountered & Learnings

### • `No objects to concatenate`

* Occurred when no categorical columns were present
* Fixed by conditionally applying encoding

### • `Least populated class has only 1 member`

* Caused by using `stratify=y` with insufficient class samples
* Resolved by removing stratification

### • `At least one array or dtype is required`

* Occurred due to empty feature matrix
* Fixed by verifying feature columns before model training

---

## 🧠 Key Learnings

* Always verify dataset shape before modeling
* Choose **Classifier vs Regressor** based on target type
* Handle categorical encoding carefully
* Read error messages—they guide the fix

---

## 🛠️ Tools & Libraries Used

* Python
* Pandas
* NumPy
* Scikit-learn
* Jupyter Notebook

---

## ✅ Conclusion

This project highlights the importance of **proper preprocessing**, **correct model selection**, and **debugging common ML errors**. Following a structured workflow ensures reliable and reproducible machine learning results.

---

