# 🚗 Car Price Prediction using Machine Learning  
### CodeAlpha – Data Science Internship  
### Task 3

---

## 📌 Project Overview  
This project aims to build a **Machine Learning model** that predicts the **selling price of used cars** based on multiple input features such as:

- Car Brand  
- Year  
- Present Showroom Price  
- Kilometers Driven  
- Fuel Type  
- Transmission  
- Selling Type  
- Number of Previous Owners  

The model uses **Random Forest Regression** to deliver accurate predictions.

---

## 📂 Dataset  
The dataset used in this project is **car data.csv**, which contains the following columns:

| Feature | Description |
|--------|-------------|
| Car_Name | Name of the car model |
| Year | Manufacturing year |
| Selling_Price | Selling price (Target Variable) |
| Present_Price | Showroom price of the car |
| Driven_kms | Total kilometers driven |
| Fuel_Type | Petrol/Diesel/CNG |
| Selling_type | Dealer or Individual |
| Transmission | Manual / Automatic |
| Owner | Number of previous owners |

---

## 🧠 Machine Learning Approach

### **1. Data Preprocessing**
- Dropping `Car_Name` (categorical with high unique values)
- Handling missing values using `SimpleImputer`
- Standardizing numeric columns using `StandardScaler`
- Encoding categorical columns using `OneHotEncoder`

### **2. Model Used**
- **RandomForestRegressor**  
Chosen for:
- High performance  
- Ability to handle nonlinear relationships  
- Robustness to outliers  

### **3. Train/Test Split**
- 80% training  
- 20% testing  

### **4. Evaluation Metrics**
- **RMSE (Root Mean Squared Error)**
- **R² Score (Coefficient of Determination)**

---

## 📊 Model Performance

| Metric | Score |
|--------|--------|
| **RMSE** | 0.9341 |
| **R² Score** | 0.9621 |

✔ The model achieves **96.21% accuracy**, showing excellent prediction ability.

---

## 🧾 Code Used (Main Script)

```python
# (Main model code included in the project)
# See file: car_price_prediction.py
