# Predict Energy Consumption

This project aims to **predict daily energy consumption** using machine learning techniques based on multiple temporal and environmental features.

---

##  Objectives

- Predict 3 different target variables related to energy usage.
- Use regression models to identify the patterns and forecast values.
- Analyze data to optimize energy usage and help decision-makers.

---

##  Project Structure

```
Predict_Energy_Consumption/
├── Datasets/
├── notebooks/
├── scripts/
├── models/
├── outputs/
├── README.md
└── requirements.txt
```

---

##  Data

The dataset is stored in the `Datasets/` folder. It contains temporal features such as:

- Date and Time
- Temperature
- Humidity
- Wind Speed
- Solar Radiation
- etc.

---

##  Targets

This project has **3 separate target variables**. Therefore, we trained **3 different models**:

1. `target_1` - Main energy consumption metric
2. `target_2` - Peak time load
3. `target_3` - Energy use in off-peak periods

Each model was trained and evaluated separately.

---

##  Models Used

We experimented with several regression models, including:

- Linear Regression
- Random Forest Regressor
- XGBoost Regressor

Each model was evaluated using:

- RMSE (Root Mean Squared Error)
- MAE (Mean Absolute Error)
- R² Score

---

##  Results

| Model Type        | Target       | R² Score | RMSE   |
|------------------|--------------|----------|--------|
| XGBoost          | target_1     | 0.9792     | 0.1442   |
| Random Forest    | target_2     | 0.9797     | 0.1423   |
| Linear Regression| target_3     | 0.9900     | 0.0999   |

---

##  How to Run

```bash
pip install -r requirements.txt
jupyter notebook notebooks/main_model.ipynb
```

---

## 📷 Visualizations

All visual outputs such as correlation matrices and prediction plots are stored in the `outputs/` folder.

---

##  Requirements

All dependencies are listed in the `requirements.txt` file.

---

##  Author

**Fathy Ahmed**  
Computer Vision Engineer  
[LinkedIn](https://www.linkedin.com/in/fathyahmed106/) | [GitHub](https://github.com/FathyAhmed106)

