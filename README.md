# Spaceship Titanic - Top 8% Kaggle Solution

This repository contains the code and methodology for a successful submission to the Kaggle "Spaceship Titanic" competition. The goal is to predict which passengers were transported to an alternate dimension during the Spaceship Titanic's collision with a spacetime anomaly.

**This solution achieved a rank of 175th out of over 2,300 competitors, placing it in the top 8% of all submissions.**

---

## Final Result

- **Kaggle Rank:** 175 / 2300+ (Top 8%)
- **Final CV Accuracy:** **0.82020** (achieved after optimizing the classification threshold)

---

## Exploratory Data Analysis (EDA)

A thorough EDA was conducted to understand the dataset's characteristics and inform feature engineering decisions. Key areas of investigation included:

-   **Target Class Balance:** Verified the distribution of the `Transported` variable to ensure no significant class imbalance.
-   **Categorical Drivers:** Analyzed the impact of features like `HomePlanet`, `Destination`, and `VIP` status on transportation, with a particular focus on `CryoSleep` as a strong predictor.
-   **Expenditure Behavior:** Visualized spending habits across amenities (`RoomService`, `FoodCourt`, `Spa`, `VRDeck`, etc.) using log-scale distributions to differentiate between "Zero-Spenders" and "Luxury-Spenders."
-   **Feature Correlations:** Generated a heatmap to quantify relationships between numerical features and the target variable, identifying multicollinearity and strong predictors.

These insights were crucial for validating the "Golden Rules" of feature engineering, especially for group-based imputations and the creation of specific spending ratio features.

---

## Core Strategy

The success of this model is built on three key pillars: sophisticated feature engineering, a robust validation strategy to prevent overfitting, and careful optimization.

### 1. Advanced Feature Engineering

Instead of relying on simple imputation, this solution creates powerful new features by inferring relationships within the data.

- **Group & Family Imputation (The "Golden Rules"):** Missing values for `HomePlanet`, `Destination`, and `Cabin` were filled by analyzing passengers traveling in the same group (`GroupId`) or sharing a `Surname`. This leverages the logical assumption that travel companions or family members share these attributes.
- **Behavioral & Spending Features:** New features like `TotalSpent`, `LuxurySpent`, and `LuxuryRatio` were created from the spending columns. This not only captures passenger behavior but was also used to logically deduce `CryoSleep` status—passengers with any spending could not have been in cryosleep.
- **Spatial Features:** The `Cabin` column was split into `Deck`, `Num`, and `Side`. Critically, `Num` was kept as a numerical feature, allowing the model to capture spatial patterns and a passenger's location along the ship's decks.

### 2. Robust Validation: Seed-Averaged Cross-Validation

To ensure the model generalizes well to unseen data and provides a stable score, a **Seed-Averaged Cross-Validation** strategy was implemented.

- **Process:** The model was trained using a 5-Fold Stratified Cross-Validation. This entire process was then repeated three times, each with a different random seed (`42`, `123`, `2024`).
- **Benefit:** The final out-of-fold (OOF) and test predictions are an average of all 15 models (3 seeds x 5 folds). This technique significantly reduces variance and the "luck of the draw" from a single data split, leading to a more reliable and robust solution.

### 3. Targeted Optimization

- **Model Selection:** `CatBoostClassifier` was chosen for its excellent handling of categorical features, which are abundant in this dataset.
- **Hyperparameter Tuning:** The appendix of the notebook shows how **Optuna** was used to perform a Bayesian search for the best hyperparameters (`learning_rate`, `depth`, `l2_leaf_reg`, etc.), ensuring the model's architecture was optimized for this specific problem.
- **Threshold Optimization:** After generating OOF probability predictions, a linear search was performed to find the optimal classification threshold (0.47) that maximized the accuracy score. This is a crucial final step that boosts performance beyond the default 0.5 threshold.
 - **Hyperparameter Tuning:** The appendix of the notebook shows how **Optuna** was used to perform a Bayesian search for the best hyperparameters (`learning_rate`, `depth`, `l2_leaf_reg`, `bagging_temperature`, `random_strength`, etc.), ensuring the model's architecture was optimized for this specific problem.

---

## How to Reproduce the Result

Follow these steps to run the solution and generate the `submission.csv` file.

### Prerequisites

- Python 3.x
- A Python virtual environment (recommended)

### Setup

1.  **Clone the repository or download the files.**
2.  **Activate the virtual environment:**
    -   Windows: `.\venv\Scripts\activate`
    -   Linux/macOS: `source venv/bin/activate`
3.  **Install dependencies:**
    The main notebook contains a cell to install all required packages.
    Install ipykernel to run the notebook.
    ```python
    %pip install pandas numpy scikit-learn catboost optuna
    ```

### Execution

1.  Launch Jupyter Notebook or JupyterLab.
2.  Open `Spaceship_Titanic_aistudio_81870_best_treshold.ipynb`.
3.  Run all cells sequentially from top to bottom.

The notebook will automatically:
- Load the data from the `spaceship-titanic/` directory.
- Perform all feature engineering steps.
- Train the seed-averaged CatBoost models.
- Optimize the threshold.
- Generate the final `submission.csv` file in the root directory.

---

## File Structure

```
├── spaceship-titanic/
│   ├── train.csv
│   └── test.csv
├── Spaceship_Titanic_aistudio_81870_best_treshold.ipynb
├── submission.csv
└── README.md
```
- **`Spaceship_Titanic_aistudio_81870_best_treshold.ipynb`**: The primary Jupyter Notebook containing the complete, commented pipeline.
- **`spaceship-titanic/`**: Contains the original competition data.
- **`submission.csv`**: The final prediction file generated by the notebook.
- **`README.md`**: This file.
