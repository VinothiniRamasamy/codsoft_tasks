# Iris Flower Classification

Machine learning project to classify Iris flowers into three species — **Setosa**, **Versicolor**, and **Virginica** — based on their sepal and petal measurements.

## Dataset

The [Iris Species dataset](https://www.kaggle.com/datasets/uciml/iris) from Kaggle, containing 150 samples with the following features:

- `sepal_length`
- `sepal_width`
- `petal_length`
- `petal_width`
- `species` (target variable)

## Project Workflow

1. **Data Loading & Exploration** — Loaded the dataset and examined summary statistics (`describe()`, `head()`).
2. **Visualization** — Used Seaborn pairplots to visualize relationships between features across species.
3. **Data Preparation** — Split features (`X`) and target (`y`), then divided into training (70%) and test (30%) sets.
4. **Model Training** — Trained a K-Nearest Neighbors (KNN) classifier with `n_neighbors=3`.
5. **Evaluation** — Measured performance using accuracy score and classification report (precision, recall, F1-score).
6. **Prediction** — Tested the model on new, unseen flower measurements.

## Tech Stack

- Python
- Pandas
- NumPy
- Matplotlib & Seaborn
- Scikit-learn

## Model Used

**K-Nearest Neighbors (KNN)** Classifier (`n_neighbors=3`)

## Results

The model achieved high accuracy on the test set, with strong precision, recall, and F1-scores across all three species.

## How to Run

1. Clone this repository:
   ```bash
   git clone https://github.com/VinothiniRamasamy/iris-flower-classification.git
   ```
2. Install dependencies:
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn
   ```
3. Open the `.ipynb` notebook in Jupyter Notebook, Kaggle, or Google Colab and run all cells.

## Author

**Vinothini Ramasamy**
B.Tech, Artificial Intelligence and Data Science
