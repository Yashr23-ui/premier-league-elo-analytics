# ⚽ Premier League Match Outcome Prediction & Team Strength Analytics

> ⚡ This project combines machine learning with football analytics to model team strength, match balance, and outcome prediction using Elo ratings and time-aware feature engineering.

## 📌 Overview

This project explores **Premier League match outcome prediction** using machine learning, enhanced with **football-specific feature engineering** and a dynamic **Elo rating system**.

Rather than treating this as a simple classification problem, the project evolves into a **sports analytics pipeline** that combines:

- Predictive modeling  
- Team strength analysis  
- Match balance interpretation  

The goal is not just to predict outcomes, but to **understand the structure of football matches through data**.

---

## 🎯 Objectives

- Predict match outcomes: **Home Win, Draw, Away Win**
- Model **team strength dynamically over time**
- Analyze **home advantage and match balance**
- Understand why certain outcomes (especially Draws) are harder to predict

---

## 📂 Dataset

- Historical **Premier League match data (1992–2023)**
- Includes:
  - Match date, teams
  - Goals scored (Home & Away)
  - Full Time Result (FTR)

---

## 🧠 Project Pipeline

### 1. Data Preprocessing
- Cleaned dataset and handled data types
- Converted dates and sorted chronologically
- Ensured **time-aware processing** to avoid data leakage

---

### 2. Feature Engineering (Core Strength of Project)

#### 🔹 Rolling Team Performance
- `home_goals_avg`, `away_goals_avg`
- `home_conceded_avg`, `away_conceded_avg`

#### 🔹 Matchup Features
- `strength_diff`
- `attack_diff`
- `defense_diff`

#### 🔹 Balance Features (Critical for Draw Prediction)
- `abs_strength_diff`
- `abs_attack_diff`
- `abs_defense_diff`

#### 🔹 Expected Match Intensity
- `expected_total_goals_proxy`
- `expected_total_conceded_proxy`

---

### 🔥 3. Elo Rating System (Key Contribution)

A dynamic Elo system was implemented to model **team strength evolution over time**.

For each match:
- Pre-match ratings:
  - `home_elo`
  - `away_elo`
- Strength gap:
  - `elo_diff`

Elo updates after every match using:

\[
R_{new} = R_{old} + K(S - E)
\]

This allows the model to capture:
- Long-term dominance  
- Form fluctuations  
- Relative matchup strength  

---

### 4. Model Training

Two models were used:

- **Logistic Regression** (baseline)
- **Random Forest Classifier**

Key design choices:
- **Time-based train/test split**
- **Class imbalance handling (`class_weight='balanced'`)**
- Evaluation beyond accuracy

---

### 5. Evaluation

Metrics used:
- Accuracy
- Classification Report
- Confusion Matrix
- Feature Importance (Random Forest)

---

## 📊 Results

| Model | Accuracy |
|------|--------|
| Logistic Regression | ~51.7% |
| Random Forest | ~52.5% |

---

## 🔍 Key Insights

### ⚽ 1. Elo is the Most Informative Feature
- `elo_diff` emerged as one of the most important predictors
- Captures team strength more effectively than raw statistics

---

### 🏟️ 2. Home Advantage Exists
- Home teams:
  - Win more often
  - Score more goals on average
- This explains strong model performance on Home Wins

---

### ⚖️ 3. Draws Are Structurally Hard to Predict
- Draws occur when:
  - Teams are closely matched
  - `abs_elo_diff` is low
- This makes them inherently less separable for ML models

---

### 📈 4. Team Strength is Dynamic
Elo evolution shows:
- **Manchester United** dominance in earlier eras  
- **Manchester City** rise in modern football  
- Fluctuations for clubs like Arsenal and Chelsea  

---

### 🧠 5. Feature Engineering > Model Complexity
- Biggest improvements came from:
  - Fixing feature logic
  - Adding domain-specific features (Elo)
- Not from switching models

---

## 📌 Example Outputs

- Team strength rankings (Elo)
- Elo evolution plots
- Confusion matrices
- Feature importance analysis

---

## 🚀 Future Improvements

- Incorporate **player-level data**
- Add **expected goals (xG)** metrics
- Use **advanced models (XGBoost / Neural Networks)**
- Build a **real-time match prediction app**
- Include **season-based Elo resets**

---

## 🧠 Learnings

This project highlights that:

- Sports ML requires **domain understanding**
- Data leakage and feature bugs can severely impact results
- Real-world prediction problems are **inherently noisy**
- Good features matter more than complex models

---

## 🛠️ Tech Stack

- Python  
- Pandas, NumPy  
- Scikit-learn  
- Matplotlib, Seaborn  

---

## 👤 Author

**Yash Rana**  
Aspiring ML Engineer | Interested in Sports Analytics (Football & F1)
