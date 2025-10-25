# PriceSense

**Predict product prices using machine learning.**

---

## Project Overview
PriceSense is a machine learning project that predicts product prices based on features like category, brand, weight, rating, discount, and stock. The project includes data preprocessing, feature encoding, model training, and visualizations for insights.

---

## Dataset
- `pricesense_500.csv` – 500 rows of product data
- Features:
  - `Product_ID` – unique identifier
  - `Category` – product category
  - `Brand` – product brand
  - `Weight_kg` – product weight
  - `Rating` – customer rating
  - `Discount_Percent` – discount applied
  - `Stock` – units available
  - `Price` – product price (target)

---

## Key Steps
1. Load and explore the dataset  
2. Preprocess data (encoding categorical features, scaling numeric features)  
3. Split data into training and testing sets  
4. Train regression models (Linear Regression, Random Forest, etc.)  
5. Evaluate model performance (MSE, R²)  
6. Predict prices for new products  
7. Visualize data and model predictions  

---

## Visualizations
- Price distribution  
- Price vs numeric features (weight, rating, discount, stock)  
- Category vs Price  
- Brand vs Price  
- Actual vs Predicted Prices  

---

## Tools & Libraries
- Python 3  
- Pandas, NumPy  
- Scikit-learn  
- Matplotlib, Seaborn  
- Google Colab  

---

## How to Run
1. Upload `pricesense_500.csv` to Colab or local environment  
2. Run the notebook `PriceSense_Project.ipynb`  
3. Explore data, train model, and generate predictions  
4. View visualizations  

---

## License
This project is open-source and free to use for learning purposes.
