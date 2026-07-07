<<<<<<< HEAD
# 🚢 Titanic Survival Prediction

A beginner-friendly machine learning project that predicts whether a passenger survived the Titanic disaster, using the classic [Kaggle Titanic dataset](https://www.kaggle.com/competitions/titanic/data).

## 📊 Dataset

Sourced from Kaggle's Titanic competition. Contains passenger info like age, gender, ticket class, fare, cabin, and survival status.

- `train.csv` — 891 passengers with known survival outcome (labeled)
- `test.csv` — 418 passengers to predict (unlabeled, used for competition submission)

## 🛠️ Approach

1. **Data Cleaning**
   - Filled missing `Age` using median age per passenger title (Mr/Mrs/Miss/etc.)
   - Filled missing `Embarked` with the mode
   - Filled missing `Fare` with the median
   - Converted `Cabin` into a binary `HasCabin` flag (too sparse to use directly)

2. **Feature Engineering**
   - Extracted `Title` (Mr, Mrs, Miss, Master, Rare) from passenger names
   - Created `FamilySize` and `IsAlone` from `SibSp` + `Parch`
   - Binned `Age` and `Fare` into categorical ranges
   - One-hot encoded categorical features

3. **Modeling**
   - Logistic Regression (with feature scaling)
   - Random Forest Classifier
   - Evaluated with accuracy, precision, recall, F1-score, and 5-fold cross-validation

## 📈 Results

| Model | Accuracy | Precision | Recall | F1 |
|---|---|---|---|---|
| Logistic Regression | ~82-84% | ~0.79 | ~0.78 | ~0.79 |
| Random Forest | ~80-82% | ~0.78 | ~0.69 | ~0.73 |

**Top predictive features:** Title (Mr), Sex, Fare, Passenger Class, Age — reflecting the historical "women and children first" evacuation priority.

## 🚀 How to Run

### On Kaggle
1. Create a new notebook in the [Titanic competition](https://www.kaggle.com/competitions/titanic)
2. Upload `titanic_kaggle.py` or paste its contents into a notebook cell
3. Run — it auto-detects the Kaggle input path and generates `submission.csv`

### Locally
```bash
pip install pandas scikit-learn numpy
python titanic_kaggle.py
```
Place `train.csv` and `test.csv` in the same folder first.

## 📁 Files

- `titanic_kaggle.py` — full pipeline: cleaning, feature engineering, training, submission generation
- `submission.csv` — Kaggle competition submission output

## 📝 License

Open source — free to use and modify.
=======
# titanic-survival-prediction
Titanic survival prediction using Logistic Regression and Random Forest
>>>>>>> d697d90af3ecb2f4f73715340d5de99da0a09472
