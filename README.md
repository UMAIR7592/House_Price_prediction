# 🏠 House Price Prediction System

![Python](https://img.shields.io/badge/Python-3.9%2B-blue)
![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-orange)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626)

A machine learning project that **predicts the price of a house** from its features such as area income, house age, rooms, population and location.

The whole project lives in one Jupyter notebook: `House_Price_Prediction.ipynb`. It covers data loading, exploration, feature engineering, model comparison, tuning, evaluation, saving the model and predicting the price of a new house.

---

## ✨ Features

- Loads the **California Housing** dataset automatically (or your own CSV file)
- Exploratory data analysis with charts: price distribution, correlation heatmap, price map
- Data cleaning and **feature engineering** (rooms per bedroom, rooms per person, income per room)
- Outlier handling that learns its limits **only from training data** (no data leakage)
- Compares 4 models with 5-fold cross-validation:
  - Linear Regression
  - Ridge Regression
  - Random Forest
  - Hist Gradient Boosting
- Hyperparameter tuning with `RandomizedSearchCV`
- Evaluation with **R², MAE and RMSE** (errors shown in dollars)
- Charts: actual vs predicted, residuals, feature importance
- Saves the trained model to `house_price_model.joblib`
- `show_prediction(...)` function that prints an estimated price and a likely price range for any house

---

## 📊 Dataset

| Item | Details |
|---|---|
| Source | California Housing, built into scikit-learn (`fetch_california_housing`) |
| Target | `Price` (house value, in units of **$100,000**) |
| Original features | `MedInc`, `HouseAge`, `AveRooms`, `AveBedrms`, `Population`, `AveOccup`, `Latitude`, `Longitude` |

| Feature | Meaning |
|---|---|
| `MedInc` | Median income of the area (in $10,000s, so 5 = $50,000) |
| `HouseAge` | Age of the house in years |
| `AveRooms` | Average number of rooms |
| `AveBedrms` | Average number of bedrooms |
| `Population` | Population of the area |
| `AveOccup` | Average number of people living in a house |
| `Latitude`, `Longitude` | Location of the house |

> The notebook needs an internet connection the first time to download the dataset. If the download fails, it switches to clearly labelled **synthetic backup data** so the code still runs. Use real data for real results.

---

## 🛠️ Tech Stack

- Python 3.9+
- NumPy, Pandas
- Matplotlib, Seaborn
- scikit-learn
- joblib
- Jupyter Notebook (or VS Code / Google Colab)

---

## 🚀 Getting Started

### 1. Clone or download the project

```bash
git clone https://github.com/UMAIR7592/<your-repository-name>.git
cd <your-repository-name>
```

### 2. Install the libraries

```bash
pip install numpy pandas matplotlib seaborn scikit-learn joblib notebook
```

### 3. Open the notebook

```bash
jupyter notebook House_Price_Prediction.ipynb
```

Then choose **Run → Run All Cells**.

You can also upload the notebook to [Google Colab](https://colab.research.google.com) and run it there with no installation.

---

## 💡 How to Predict a House Price

After running all cells, use the `show_prediction` function in the last section:

```python
show_prediction(
    MedInc=8.0,          # area median income ($80,000)
    HouseAge=15,         # years
    AveRooms=6.5,
    AveBedrms=1.0,
    Population=1200,
    AveOccup=2.8,
    Latitude=37.8,
    Longitude=-122.4,
)
```

Output format:

```
Estimated price : $xxx,xxx
Likely range    : $xxx,xxx  to  $xxx,xxx
```

(The actual numbers depend on the trained model.)

For step-by-step input, set `RUN_INTERACTIVE = True` in the interactive cell. The notebook then asks you for each value.

### Using the saved model in another script

```python
import joblib
artifact = joblib.load("house_price_model.joblib")
model = artifact["model"]
```

---

## 🗂️ Project Structure

```
.
├── House_Price_Prediction.ipynb   # the complete project
├── house_price_model.joblib       # created after you run the notebook
└── README.md
```

---

## 🔍 How It Works

1. **Load** the data and check its shape and missing values.
2. **Explore** it with charts to see which features relate to price.
3. **Prepare** it: remove duplicates, add new features, split into train (80%) and test (20%) sets, and clip outliers using training-set limits.
4. **Compare** four regression models with cross-validation.
5. **Tune** the best model (Hist Gradient Boosting) with randomized search.
6. **Evaluate** it on the test set, which the model has never seen, and check feature importance.
7. **Save** the model and use it to predict new houses.

The metrics (R², MAE, RMSE) are printed in **Step 6** of the notebook, so you always see the results from your own run.

---

## ⚠️ Limitations

- The model is trained on **California** data. It will **not** give accurate prices for houses in other countries or cities (for example Pakistan) unless you train it on data from that area.
- Prices are for the time period of the dataset and do not include inflation or market changes.
- The model only knows the features listed above. It does not know about things like interior condition, number of bathrooms, or nearby schools.
- The predicted range is an approximation based on the model's average error. It is not a guarantee.

---

## 🔮 Future Improvements

- Train on a local dataset (for example, Pakistani property listings)
- Add more features: bathrooms, plot size, distance to the city centre, nearby facilities
- Try XGBoost or LightGBM
- Build a web app (Streamlit or Flask) so anyone can enter house details in a form

---

## 👤 Author

**Muhammad Umair**
BS Artificial Intelligence, University of Engineering and Technology (UET), Lahore

- GitHub: [UMAIR7592](https://github.com/UMAIR7592)
- LinkedIn: [umair-me](https://www.linkedin.com/in/umair-me)
- Email: 2025sai090@student.uet.edu.pk
