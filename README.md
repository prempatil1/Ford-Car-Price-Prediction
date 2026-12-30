# Ford Car Price Prediction

[View the notebook](./ford_car_price_prediction.ipynb) · [Run in Google Colab](#run-in-google-colab)

How does a linear regression model handle car names like Fiesta and Focus? I trained two models to predict Ford car prices, changing how I represented three categorical features — `model`, `transmission` and `fuelType`.

## Results

Both models used the same 80/20 train-test split with `random_state=42`. The notebook reports the following scores on the test set.

| Encoding | Input features | Test R² |
| --- | ---: | ---: |
| One-hot encoding with `pd.get_dummies()` | 34 | **0.8464** |
| Integer labels with `LabelEncoder` | 8 | 0.7366 |

The one-hot model had the higher test R² in this run. Its adjusted R² was 0.8450.

## What I learned

If Fiesta gets the code `5` and Focus gets `6`, linear regression treats the difference as a numerical step. Car names have no natural order. One-hot encoding lets the model estimate a separate price difference for each model relative to a reference category.

**A limitation of this comparison** is that I converted the entire one-hot feature table to integers. For one Fiesta, that changed `engineSize` from 1.5 to 1 and `mpg` from 40.3 to 40. The other model kept the decimals, so encoding alone may not explain the difference in scores.

For a fairer comparison, I would preserve the numeric values in both versions, split the data first and fit all encoders and scalers on the training set only.

## Data and exploration

The notebook uses 17,966 rows from `ford.csv`. The target is `price`. Alongside the three categorical features, the model uses `year`, `mileage`, `tax`, `mpg` and `engineSize`.

I checked for missing values, plotted the price distribution, compared prices across car categories and explored how price varies with mileage.

## Run in Google Colab

1. Get `ford.csv` from the **Ford Car Price Prediction** dataset listed under **Input** in [Akarsh Vyas's Kaggle notebook](https://www.kaggle.com/code/akarshvyas/notebook9fdd2dc0b8), the learning reference for this exercise.
2. Download [ford_car_price_prediction.ipynb](./ford_car_price_prediction.ipynb) and open it in [Google Colab](https://colab.research.google.com/) using **File → Upload notebook**.
3. In the **Files** panel, upload `ford.csv` to the session's working directory.
4. Select **Runtime → Run all** to generate the plots and compare the models.

**Python libraries** · pandas, NumPy, Matplotlib, Seaborn and scikit-learn
