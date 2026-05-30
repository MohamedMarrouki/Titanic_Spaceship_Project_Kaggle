# 🚀 Spaceship Titanic - Passenger Survival Prediction (Kaggle Competition)

This project is my solution to the Kaggle competition: **Spaceship Titanic**.

The objective is to predict whether a passenger was **transported to another dimension** after a spaceship accident, based on personal, travel, and spending information.

---

## 📌 Problem Description

This is a **binary classification problem**:

- **Target variable:** `Transported` (True / False)
- **Task:** Predict whether each passenger was transported to an alternate dimension.

Unlike the original Titanic dataset, this dataset contains more **modern and structured features**, including spending behavior and cabin segmentation.

---

## 📊 Dataset Overview

The dataset is provided by Kaggle:

- **Train set:** labeled data (`Transported`)
- **Test set:** unlabeled data for prediction

### Key features:

- PassengerId
- HomePlanet
- CryoSleep
- Cabin (Deck / Number / Side)
- Destination
- Age
- VIP
- RoomService
- FoodCourt
- ShoppingMall
- Spa
- VRDeck
- Name

---

## 🧠 Approach

The project follows a complete machine learning pipeline:

### 1. Data Cleaning
- Handling missing values in numerical and categorical features
- Splitting Cabin into useful components (Deck, Number, Side)
- Filling missing values using median/mode strategies

---

### 2. Feature Engineering
- Total spending feature:
  - `TotalSpent = RoomService + FoodCourt + ShoppingMall + Spa + VRDeck`
- Spending behavior flags:
  - No spending indicator
- Cabin decomposition:
  - Deck, Side, Cabin group
- Encoding categorical variables

---

### 3. Preprocessing
- One-hot encoding for categorical variables
- Label encoding where appropriate
- Feature scaling (if required for specific models)

---

### 4. Model Training

Several machine learning models were tested:

- Logistic Regression
- Random Forest
- Gradient Boosting models
- **XGBoost (best performing model)**

---

## 🚀 Final Model

The best performance was achieved using:

- **XGBoost Classifier**
- Hyperparameter tuning (manual / Optuna-based)
- Cross-validation for robustness
- Probability-based prediction

---

## 📈 Evaluation Metric

The competition uses:

- **Accuracy score**

The model outputs:
- Probability of `Transported = True`

---

## 🏆 Results

- Validation Accuracy: ~**0.79 – 0.82**
- Kaggle Public Score: **0.80313**

---

## 🛠️ Technologies Used

- Python 🐍
- Pandas
- NumPy
- Scikit-learn
- XGBoost
- Matplotlib / Seaborn

---

## 📌 Key Learnings

- Feature engineering is crucial (especially spending behavior)
- Cabin decomposition significantly improves performance
- Handling missing values carefully is essential
- Tree-based models perform best on structured tabular data

---

## 🔮 Future Improvements

- Advanced feature engineering (interaction features)
- Automated hyperparameter tuning (Optuna)
- Ensemble models (XGBoost + LightGBM + CatBoost)
- Deep learning approaches for tabular data
- More robust cross-validation strategies

---

## 👤 Author

- Data Scientist & AI Engineer
- Focused on Machine Learning, Deep Learning, and Reinforcement Learning

---

## 📎 Acknowledgements

- Kaggle Spaceship Titanic Competition
- Scikit-learn documentation
- XGBoost documentation