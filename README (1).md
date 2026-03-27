# 🏠 House Price Prediction - Regression Models

A machine learning project that predicts house prices using multiple regression algorithms.

---

## 📂 Dataset

- **File:** `house_prices.csv`
- **Size:** 1000 rows × 8 columns
- **Features:**

| Feature | Description |
|---------|-------------|
| Square_Footage | Size of the house in square feet |
| Num_Bedrooms | Number of bedrooms |
| Num_Bathrooms | Number of bathrooms |
| Year_Built | Year the house was built |
| Lot_Size | Size of the lot |
| Garage_Size | Size of the garage |
| Neighborhood_Quality | Quality score of the neighborhood |
| House_Price | 🎯 Target variable |

---

## 🤖 Models Used

| Model | Library |
|-------|---------|
| Linear Regression | scikit-learn |
| Lasso with Polynomial Features | scikit-learn |
| XGBoost Regressor | xgboost |
| GAM (Generalized Additive Model) | pygam |

---

## 🔄 Project Workflow

1. **Import Libraries**
2. **Load Dataset**
3. **Exploratory Data Analysis (EDA)** — histograms, boxplots, scatter plots, correlation heatmap
4. **Data Preprocessing** — remove duplicates, check missing values, detect outliers (IQR + Z-Score)
5. **Split Data** into training (70%) and testing (30%) — done once for all models
6. **Train & Evaluate** all 4 models
7. **Compare Results** in a summary table

---

## 🐛 Bugs Fixed

| Bug | Description |
|-----|-------------|
| Duplicate `train_test_split` | Data was split twice with different `random_state` values, causing models to train and evaluate on different splits |
| Lasso hardcoded degree | `PolynomialFeatures(1)` was used instead of `PolynomialFeatures(degree)` inside the loop, making all iterations identical |
| XGBoost inconsistent split | XGBoost used `x_train` (from the first split) while evaluation used `y_test` (from the second split) |

---

## 📊 Evaluation Metrics

Each model is evaluated using:
- **R² Score** — how well the model explains variance (closer to 1 = better)
- **Mean Absolute Error (MAE)** — average prediction error in dollars
- **Mean Squared Error (MSE)** — penalizes large errors more

---

## ▶️ How to Run

1. Clone the repository:
```bash
git clone https://github.com/YOUR_USERNAME/House-Price-Prediction-Regression.git
cd House-Price-Prediction-Regression
```

2. Install dependencies:
```bash
pip install -r requirements.txt
```

3. Place `house_prices.csv` in the same folder, then open the notebook:
```bash
jupyter notebook House_Price_Prediction_Regression.ipynb
```

---

## 🛠️ Requirements

See `requirements.txt` for all dependencies.

---

## 👤 Author

Made with ❤️ as part of a university project.
