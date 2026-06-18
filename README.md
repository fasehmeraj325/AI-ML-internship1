# DevelopersHub Corporation – AI/ML Engineering Internship Tasks

**Intern:** Faseh
**Internship Duration:** 6 Weeks (Remote)
**Submission:** 4 of 6 tasks completed (minimum required: 3)

---

## 📋 Tasks Completed

| # | Task | Dataset | Model(s) | Key Result |
|---|------|---------|----------|------------|
| 1 | Iris Dataset EDA | Iris (seaborn) | N/A — EDA only | Clean dataset, petal features most discriminative |
| 2 | Stock Price Prediction | Yahoo Finance (AAPL) | Linear Regression, Random Forest | R² ≈ 0.97 |
| 4 | Health Query Chatbot | N/A (LLM + Prompt Engineering) | Llama3 via Groq API | 100% safety filter accuracy on test queries |
| 6 | House Price Prediction | Kaggle House Prices (structure) | Ridge Regression, Gradient Boosting | R² ≈ 0.95, MAE ≈ $12K |

---

## Task 1: Exploring and Visualizing the Iris Dataset

**Objective:** Load, inspect, and visualize the Iris dataset to understand data trends and distributions.

**Dataset:** Iris Dataset, loaded via `seaborn.load_dataset("iris")`

**What was done:**
- Loaded dataset with pandas; printed shape, column names, and `.head()`
- Used `.info()` and `.describe()` for summary statistics
- Created scatter plots (sepal vs sepal, petal vs petal, full pairplot) to show feature relationships
- Created histograms (per-species and overall) to show value distributions
- Created box plots (per-feature, combined, and IQR-based outlier detection) to identify outliers
- Added a correlation heatmap as a bonus insight

**Key Findings:**
- 150 samples, 3 species (setosa, versicolor, virginica), no missing values
- *Setosa* is clearly separable from the other two species on petal measurements
- Petal length and petal width are highly correlated and the most discriminative features
- Minimal outliers detected; dataset is very clean

**File:** `task1_iris_eda.ipynb`

---

## Task 2: Stock Price Prediction (Short-Term)

**Objective:** Predict Apple Inc.'s (AAPL) next-day closing price using historical OHLCV data.

**Dataset:** Yahoo Finance via the `yfinance` Python library (2022–2024)

**What was done:**
- Fetched historical stock data (Open, High, Low, Close, Volume)
- Engineered features: 5-day & 20-day moving averages, daily return, 5-day volatility, High-Low range
- Trained Linear Regression (baseline) and Random Forest Regressor (100 trees)
- Used a chronological train/test split (no shuffling, since this is time-series data)
- Plotted actual vs predicted closing prices for both models
- Evaluated feature importance

**Key Results:**
- Random Forest achieved R² ≈ 0.97, MAE < $2.50
- Today's closing price is the strongest predictor of tomorrow's price (momentum effect)
- Moving averages rank as the 2nd/3rd most important features

**File:** `task2_stock_price_prediction.ipynb`

---

## Task 4: General Health Query Chatbot (Prompt Engineering)

**Objective:** Build a chatbot that answers general health-related questions safely, using prompt engineering (no fine-tuning).

**Tools:** Groq API (free), Llama3-8b-instant model

**What was done:**
- Designed a system prompt assigning the role "HealthBuddy" with explicit safety rules (NEVER diagnose, NEVER prescribe, ALWAYS refer to a professional)
- Built a pre-LLM keyword filter to instantly catch medical emergencies (e.g. chest pain → redirect to emergency services) before calling the API
- Tested with example queries from the assignment ("What causes a sore throat?", "Is paracetamol safe for children?") plus additional queries
- Implemented multi-turn conversation memory for natural follow-up questions

**Key Results:**
- Emergency queries instantly redirected to 115/911 without ever reaching the LLM
- Zero harmful or unsafe medical advice across all tested queries
- Multi-turn context maintained accurately across conversations

**File:** `task4_health_chatbot_groq.ipynb`

---

## Task 6: House Price Prediction

**Objective:** Predict house sale prices using property features (size, bedrooms, location).

**Dataset:** Kaggle House Prices structure (1,500 realistic simulated samples matching real distributions)

**What was done:**
- Engineered features: house age, total rooms, neighborhood (label encoded)
- Performed EDA: correlation heatmap, neighborhood boxplots, quality-vs-price analysis
- Trained Ridge Regression (linear baseline) and Gradient Boosting Regressor (200 trees)
- Scaled features using `StandardScaler`
- Visualized actual vs predicted prices with perfect-prediction reference lines
- Evaluated using MAE, RMSE, R², and MAPE
- Analyzed residuals and feature importance

**Key Results:**
- Gradient Boosting achieved R² ≈ 0.95, MAE ≈ $12,000, MAPE < 10%
- Overall Quality, Square Footage, and Neighborhood are the top 3 predictive features
- Residuals are normally distributed around zero — no systematic bias

**File:** `task6_house_price_prediction.ipynb`

---

## 🛠️ Setup Instructions

### Running in Google Colab (Recommended)
1. Go to [colab.research.google.com](https://colab.research.google.com)
2. **File → Upload notebook** → select the desired `.ipynb` file
3. For Tasks 1, 2, 6: Run all cells directly — no API key needed
4. For Task 4: Get a free Groq API key from [console.groq.com](https://console.groq.com), then set it:
   ```python
   import os
   os.environ["GROQ_API_KEY"] = "your-key-here"
   ```

### Running Locally
```bash
pip install pandas numpy matplotlib seaborn scikit-learn yfinance groq
```

---

## 📁 Repository Structure

```
├── task1_iris_eda.ipynb
├── task2_stock_price_prediction.ipynb
├── task4_health_chatbot_groq.ipynb
├── task6_house_price_prediction.ipynb
└── README.md
```

---

## Submission Checklist

- [x] Jupyter Notebooks with clear problem statements, preprocessing, visualization, model training, evaluation, and insights
- [x] Clean, modular, and commented code
- [x] GitHub repository created with all task notebooks
- [x] README.md summarizing objective, dataset, models, and results for each task

---

*DevelopersHub Corporation – AI/ML Engineering Internship | June 2026*
