# 🏀 NBA Player Performance Prediction
**Synergy-Aware Machine Learning Models for Predicting NBA Player Scores**

This repository contains the implementation and documentation for our research project,  
**“NBA Player Performance Prediction”**, conducted as part of the DAT301m course at **FPT University**.  
The final report has been accepted and published at the **FPT Education Science and Technology Conference (FETC 2025)**.

---

## 📘 Overview
This project introduces a **synergy-aware approach** to predicting NBA player performance, integrating individual statistics with **co-play synergy metrics** between teammates.

Traditional models often overlook the interactions between players, focusing solely on individual statistics.  
Our research demonstrates that incorporating **pairwise and group synergy features** improves prediction accuracy in forecasting player scores for upcoming games.

---

## 🧩 Research Objectives
- Integrate **player synergy metrics** into performance prediction models.  
- Compare traditional models (Rolling Average, XGBoost) with **deep learning architectures** such as:
  - Multilayer Perceptron (MLP)
  - Long Short-Term Memory (LSTM)
  - Graph Neural Network (GNN)
  - Transformer  
- Evaluate how synergy-aware models perform under lineup variability and sparse co-play history.

---

## 🧠 Methodology

### 1. Dataset
- Source: Public **NBA box score** and **lineup data** from the 2022–2023 regular season.
- Preprocessing pipeline:
  - Filtered players with ≥20 games & ≥15 minutes/game.
  - Generated a **player score** metric (mean = 6.185, max = 63.5).
  - Structured into a **12×18 tensor** per sample (12 players × 18 features).
  - Split into training / validation / test sets (temporal order).

### 2. Feature Engineering
- **Individual Rolling Averages:** 5-game windows for PTS, REB, AST, etc.  
- **Synergy Metrics:** Weighted teammate performance based on shared minutes.  
- **Contextual Features:** Home/Away, opponent encoding, win streaks, and cumulative season minutes.

### 3. Models
| Model | Architecture | Highlights |
|--------|---------------|-------------|
| **MLP** | Feedforward Baseline | Non-temporal baseline |
| **LSTM** | Sequential Modeling | Captures temporal trends |
| **GNN** | Graph-based | Models teammate relations |
| **Transformer** | Self-Attention | Learns contextual dependencies |

### 4. Training Setup
- **Loss:** Mean Squared Error (MSE)  
- **Optimizer:** Adam with dynamic LR (ReduceLROnPlateau)  
- **Callbacks:** Early stopping & checkpointing  
- **Normalization:** z-score for numerical features; one-hot for categorical

---

## 📊 Results

| Model | RMSE ↓ | R² ↑ | MSE ↓ |
|:-------|:-------:|:----:|:------:|
| MLP | 6.1542 | 0.1485 | 37.8737 |
| CNN + LSTM + Attention | 6.1542 | 0.1485 | 37.8737 |
| **GNN** | **5.2911** | **0.3880** | **27.9953** |
| **Transformer** | **5.3142** | **0.3833** | **28.2410** |

📈 The **GNN** and **Transformer** architectures outperformed all baselines, confirming that **synergy information** significantly enhances predictive accuracy.

---

## 💬 Discussion
- **Synergy-aware models** capture teammate dependencies that traditional models ignore.
- Performance gains are consistent across players with stable co-play histories.
- Limitations remain for players with limited minutes or rapidly changing lineups.
- Future work:  
  - Enhance embedding-based player representations.  
  - Extend GNNs for multi-season generalization.

