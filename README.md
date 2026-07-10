# Ad Sale Prediction

Predict whether a customer will purchase a product based on their **Age** and **Salary** using **Logistic Regression**.

## Dataset

`DigitalAd_dataset.csv` contains 400 customer records with three columns:
- **Age** — Customer's age
- **Salary** — Customer's annual income
- **Status** — Target variable (0 = won't buy, 1 = will buy)

## Model

The notebook (`Ad_Sale_Prediction.ipynb`) implements a binary classification pipeline:

1. Load and summarize the dataset
2. Split data into features (Age, Salary) and target (Status)
3. Train/test split (75% / 25%)
4. Feature scaling using `StandardScaler`
5. Train a `LogisticRegression` classifier
6. Evaluate using confusion matrix and accuracy score
7. Predict purchase status for new customer input

## Usage

Open the notebook in Google Colab or Jupyter:

```bash
jupyter notebook Ad_Sale_Prediction.ipynb
```

Run all cells. When prompted, enter a customer's age and salary to predict whether they will buy.
