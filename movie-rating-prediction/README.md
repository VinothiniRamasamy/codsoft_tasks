# 🎬 Movie Rating Prediction with Python

Predicts a movie's rating based on features like **Genre**, **Director**, and **Actors**
using regression techniques.

## 📌 Project Overview
This project analyzes historical movie data and builds a regression model that
estimates the rating a movie would receive from users/critics. It covers:
- Data cleaning & preprocessing
- Feature engineering (genre parsing, target encoding for director/actors)
- Model training (Linear Regression & Random Forest)
- Model evaluation (RMSE, MAE, R²)
- Feature importance analysis
- Saving the trained model for reuse

## 📂 Dataset
Uses the **IMDb Movies India** dataset (or similar) with columns such as:
`Name, Year, Duration, Genre, Rating, Votes, Director, Actor 1, Actor 2, Actor 3`

> Place your dataset CSV in this folder and update `DATA_PATH` in
> `movie_rating_prediction.py` if the filename differs.

## 🛠️ Setup & Run

```bash
# 1. Clone/download this repo, then move into it
cd movie-rating-prediction

# 2. (Optional) Create a virtual environment
python -m venv venv
source venv/bin/activate      # on Windows: venv\Scripts\activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Run the script
python movie_rating_prediction.py
```

## 📊 Output
- Prints data shape, cleaning summary, and model evaluation metrics
- Saves the best model as `movie_rating_model.pkl`
- Saves a feature importance chart as `feature_importance.png` (if Random Forest wins)

## 🚀 Tech Stack
- Python
- pandas, numpy
- scikit-learn
- matplotlib, seaborn

## ✍️ Author
Your Name
