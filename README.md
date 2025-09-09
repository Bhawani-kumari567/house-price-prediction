# 🏡 House Price Prediction

## 📌 Project Overview
This project predicts house prices using Machine Learning techniques.  
The goal is to build a regression model that estimates house prices based on various features such as size, number of rooms, and quality.  
It demonstrates an end-to-end ML workflow: data preprocessing, visualization, model training, and evaluation.

---

## 📊 Dataset
- **Source**: Provided sample dataset (`project_2_sample_house_price.xlsx`)  
- **Format**: Excel (.xlsx)  
- **Target Variable**: `SalePrice`  

📌 The dataset is included in this repository, so you can directly run the notebook without downloading anything separately.

---

## ⚙️ Project Workflow
1. **Data Preprocessing**
   - Handling missing values
   - Encoding categorical features
   - Feature scaling and normalization

2. **Exploratory Data Analysis (EDA)**
   - Distribution of house prices
   - Correlation heatmap
   - Feature importance visualization

3. **Model Building**
   - Linear Regression
   - Random Forest Regressor
   - XGBoost Regressor

4. **Model Evaluation**
   - Metrics: R² Score, Mean Absolute Error (MAE)

---

## 🚀 Results
- **R² Score**: **0.9545**  
- **Mean Absolute Error (MAE)**: **15004.34**  

📌 Interpretation:  
The model explains **95.45% of the variance** in house prices.  
On average, predictions differ from actual prices by about **15,000 units**.

---

## 🛠️ Installation & Usage
Clone the repository and install dependencies:

```bash
# Clone the repo
git clone https://github.com/your-username/house-price-prediction.git
cd house-price-prediction

# Install required libraries
pip install -r requirements.txt

# Run Jupyter Notebook
jupyter notebook
