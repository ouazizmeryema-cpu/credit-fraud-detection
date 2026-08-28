# 🏦 Credit Fraud Detection

Détection de fraude bancaire par Machine Learning sur des transactions de mobile money (dataset PaySim) — pipeline complet feature engineering → modélisation → API → dashboard.

> **Statut : 🚧 En cours** — Phase actuelle : exploration des données et feature engineering terminés, modélisation à venir.

## 🎯 Objectif

Construire un système de détection de fraude bancaire de bout en bout, avec :
- Une analyse rigoureuse d'un dataset fortement déséquilibré (0.05% de fraude)
- Un feature engineering pertinent basé sur la cohérence des soldes de transaction
- Une comparaison de deux approches de modélisation (supervisée vs non-supervisée)
- Une API de scoring temps réel et un dashboard de monitoring

## 📊 Dataset

[PaySim](https://www.kaggle.com/datasets/ealaxi/paysim1) — transactions simulées de mobile money (6.3M lignes), avec des cas de fraude injectés selon des patterns réalistes.

## ✅ Avancement

- [x] Setup projet (structure, venv, environnement)
- [x] Exploration des données (EDA)
  - Distribution de la fraude (0.05% des transactions)
  - Découverte : la fraude se concentre exclusivement sur les transactions `TRANSFER` et `CASH_OUT`
- [x] Feature engineering
  - `erreurSoldeOrig` / `erreurSoldeDest` — cohérence des soldes avant/après transaction
  - `soldeOrigVideApresTransaction` — détection des comptes vidés (95.5% des fraudes vs 23% des transactions normales)
  - `ratioMontantSolde` — ratio montant transféré / solde disponible
  - Encodage one-hot du type de transaction
- [ ] Modélisation (XGBoost + comparaison Autoencoder)
- [ ] Gestion du déséquilibre de classes (SMOTE / class weights)
- [ ] Évaluation (PR-AUC, analyse coût métier)
- [ ] API de scoring temps réel (FastAPI)
- [ ] Dashboard de monitoring (Streamlit)
- [ ] Dockerisation

## 🔍 Insights clés de l'exploration

| Feature | Transactions normales | Transactions frauduleuses |
|---|---|---|
| Compte vidé après transaction | 23.1% | **95.5%** |
| Ratio montant/solde (médiane) | 6.02 | **0.9999** (≈100%) |

Ces deux résultats confirment un pattern clair : la fraude PaySim consiste systématiquement à vider intégralement le compte de la victime.

## 🛠️ Stack technique

- **Data & modélisation** : Python, Pandas, Scikit-learn, XGBoost, imbalanced-learn
- **API** : FastAPI (à venir)
- **Dashboard** : Streamlit (à venir)
- **Infra** : Docker (à venir)

## 📁 Structure du projet

\`\`\`
credit-fraud-detection/
├── data/                  # raw/processed (non versionné)
├── notebooks/             # exploration et feature engineering
├── src/
│   ├── features/          # feature engineering
│   ├── models/             # entraînement des modèles
│   ├── api/                # API FastAPI
│   └── dashboard/          # dashboard Streamlit
├── tests/
└── requirements.txt
\`\`\`

## 🚀 Installation

\`\`\`bash
git clone https://github.com/ouazizmeryema-cpu/credit-fraud-detection.git
cd credit-fraud-detection
python -m venv venv
source venv/Scripts/activate  # Windows (Git Bash)
pip install -r requirements.txt
\`\`\`

## 📝 Licence

MIT
