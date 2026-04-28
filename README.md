# 🏠 House Price Prediction

Prédiction du prix de vente de maisons à partir de 38 features numériques, en utilisant des techniques d'ensemble learning (stacking, averaging) et une optimisation bayésienne des hyperparamètres.

**Dataset :** [Ames Housing — Kaggle](https://www.kaggle.com/competitions/house-prices-advanced-regression-techniques)

---

## 📊 Résultats

### Exploration des hyperparamètres

**Gradient Boosting**

| learning_rate | RMSE | MAPE |
|---|---|---|
| 0.01 | 36 474 | 15.82% |
| 0.05 | 29 098 | 11.08% |
| **0.1** | **28 677** | **10.86%** |
| 0.2 | 29 331 | 11.28% |

**Random Forest**

| n_estimators | RMSE | MAPE |
|---|---|---|
| 50 | 29 982 | 11.56% |
| 100 | 30 033 | 11.42% |
| 200 | 29 708 | 11.35% |
| **300** | **29 204** | **11.20%** |

**XGBoost — exploration manuelle**

| learning_rate | max_depth | RMSE | MAPE |
|---|---|---|---|
| 0.01 | 3 | 32 023 | 13.45% |
| 0.01 | 5 | 31 007 | 12.18% |
| 0.05 | 3 | 25 425 | 10.64% |
| 0.05 | 5 | 27 924 | 10.43% |
| **0.1** | **3** | **24 638** | **10.03%** |
| 0.1 | 5 | 27 927 | 10.57% |
| 0.2 | 3 | 26 645 | 10.79% |
| 0.2 | 5 | 26 928 | 10.79% |

**XGBoost — GridSearchCV**
> Best params : `learning_rate=0.05, max_depth=4, gamma=0, min_child_weight=1`  
> RMSE : 25 747 | MAPE : 9.96%

**XGBoost — Bayesian Search (scikit-optimize)**
> Best params : `learning_rate=0.047, max_depth=6, n_estimators=200, min_child_weight=10, gamma=0.095, subsample=0.669, colsample_bytree=0.717`  
> RMSE : 30 150 | MAPE : **9.86%** ← meilleur MAPE individuel

---

### Ensemble Learning

| Modèle | RMSE | MAPE |
|---|---|---|
| Ensemble (Moyenne) | 31 301 | 10.13% |
| **Ensemble (Médiane)** | **30 517** | **9.90%** |
| Stacking (Linear meta) | 32 491 | 10.59% |
| Stacking (XGB meta) | 29 791 | 10.76% |

> 🏆 Meilleur RMSE global : **Stacking XGB meta** → 29 791  
> 🏆 Meilleur MAPE global : **Bayesian XGBoost** → 9.86%

---

## 🔧 Techniques utilisées

- **Preprocessing** : gestion des valeurs manquantes, statistiques descriptives
- **Modèles** : XGBoost, Gradient Boosting, Random Forest, Ridge Regression
- **Optimisation** : exploration manuelle, GridSearchCV, Bayesian Search (scikit-optimize)
- **Validation** : Cross-validation (3 folds), split train/validation/test
- **Ensemble** : Averaging (moyenne & médiane), Stacking (2 méta-modèles)

---

## 📁 Structure du projet

```
house-price-prediction/
├── notebook.ipynb       # Notebook principal
├── requirements.txt     # Dépendances
└── README.md
```

> Les fichiers `train.csv` et `test.csv` ne sont pas inclus dans ce dépôt.  
> Télécharge-les depuis [Kaggle](https://www.kaggle.com/competitions/house-prices-advanced-regression-techniques/data) et place-les à la racine du projet.

---

## 🚀 Lancer le projet

```bash
git clone https://github.com/mobardi/house-price-prediction.git
cd house-price-prediction
pip install -r requirements.txt
jupyter notebook notebook.ipynb
```

---

## 👤 Auteur

**Mohamed Ali Bardi** — [github.com/mobardi](https://github.com/mobardi)
