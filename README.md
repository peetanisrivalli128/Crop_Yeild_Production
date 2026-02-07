# Crop Yield Prediction

## Project Overview

This project predicts crop yield using machine learning based on factors such as state, district, crop type, season, and cultivated area.

A **Random Forest Regressor** is used to train the model and evaluate prediction accuracy.

---

## Dataset

The dataset contains agricultural production data with the following features:

* State_Name
* District_Name
* Crop
* Season
* Area
* Production

Yield is calculated as:

```
Yield = Production / Area
```

---

## Technologies Used

* Python
* Jupyter Notebook
* Pandas
* NumPy
* Scikit-learn

---

## Model Details

* Algorithm: Random Forest Regressor
* Train/Test Split: 80% / 20%
* Evaluation Metrics:

  * Mean Absolute Error (MAE)
  * Root Mean Squared Error (RMSE)
  * R² Score

---

## How to Run the Project

### Step 1: Install dependencies

```
pip install pandas numpy scikit-learn
```

### Step 2: Run the notebook

Open the Jupyter notebook and run all cells.

---

## Project Structure

```
Crop_Yeild/
│
├── crop_production.csv
├── crop_prediction.ipynb
└── README.md
```

---

## Output

The model prints:

* MAE
* RMSE
* R² Score

These metrics indicate how accurately the model predicts crop yield.

---

## Future Improvements

* Add more features like rainfall, temperature, and soil type
* Use advanced models (XGBoost, LightGBM)
* Deploy as a web application
