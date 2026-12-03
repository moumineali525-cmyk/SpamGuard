#Membres du groupe
MOUMOUN ALI "RC" et NDOUNDA Michel "RC"



# SpamGuard

Application qui indique si un SMS est une arnaque.
Modèle de Machine Learning (Python, scikit-learn) → API FastAPI → app Android (MVVM, Retrofit).

Dataset : Almeida, T. & Hidalgo, J. (2011). *SMS Spam Collection* [Dataset]. UCI Machine Learning
Repository. https://doi.org/10.24432/C5CC84 (licence CC BY 4.0).

## Structure

```
SpamGuard/
├── ml/data/SMSSpamCollection   dataset
├── ml/modele/                  généré par train.py (spam_model.joblib, metrics.json)
├── ml/train.py                 entraînement et évaluation
├── api/main.py                 API FastAPI
├── android/                    projet Android Studio (partie 2)
└── requirements.txt
```

## Installation

```bash
python -m venv .venv
.venv\Scripts\activate          # Windows
source .venv/bin/activate       # Linux / macOS
pip install -r requirements.txt
```

## Entraîner le modèle

```bash
python ml/train.py
```

## Lancer l'API

```bash
cd api
uvicorn main:app --reload --host 0.0.0.0 --port 8000
```

Documentation Swagger : http://localhost:8000/docs

| Méthode | URL            | Réponse                    |
|---------|----------------|----------------------------|
| GET     | /api/sante     | `{"statut": "ok"}`         |
| GET     | /api/modele    | métriques du modèle        |
| POST    | /api/analyser  | verdict, ou 422 + message  |

Exemple :
```bash
curl -X POST http://localhost:8000/api/analyser -H "Content-Type: application/json" \
  -d '{"texte": "Congratulations! You won a free iPhone. Click here to claim"}'
```

## Résultats de l'entraînement

Dataset : 5 574 messages (86,6 % ham, 13,4 % spam). Séparation 80 % / 20 % stratifiée :
4 459 messages d'entraînement, 1 115 de test (966 ham, 149 spam).

| Modèle                | Exactitude | Précision spam | Rappel spam | F1 spam |
|-----------------------|-----------:|---------------:|------------:|--------:|
| Naive Bayes           |      0,987 |          0,993 |       0,913 |   0,951 |
| Régression logistique |      0,983 |          0,939 |       0,933 |   0,936 |

Matrices de confusion (lignes = réalité, colonnes = prédiction) [ham, spam] :

| Modèle                | VN  | FP | FN | VP  |
|-----------------------|----:|---:|---:|----:|
| Naive Bayes           | 965 |  1 | 13 | 136 |
| Régression logistique | 957 |  9 | 10 | 139 |

**Modèle retenu : Naive Bayes** (meilleur F1 sur la classe spam : 0,951).

Lecture : Naive Bayes bloque presque aucun message légitime (1 faux positif) mais laisse passer
13 arnaques. La régression logistique en laisse passer 10 (meilleur rappel) au prix de 9 faux
positifs. Le choix par le F1 est un compromis ; si l'on voulait maximiser le rappel, la
régression logistique serait préférable.

Messages d'essai (probabilité de spam) : « WINNER!! ... » 100 % ; « URGENT: your account is
blocked... » 79 % ; « Hey, are we still meeting... » 0,0 % ; « Can you buy some bread... » 0,1 %.

Limite : le dataset est en anglais, le modèle reconnaît mal les arnaques en français.

## Réponses aux questions

**1. Un « modèle » qui répond toujours ham : quelle exactitude ? Pourquoi l'exactitude seule est trompeuse ?**
Le dataset contient 4 827 ham sur 5 574 messages, soit environ 86,6 % (13,4 % de spams).
Un modèle qui répond toujours « ham » aurait donc environ 87 % d'exactitude sans détecter
aucune arnaque (rappel spam = 0). Le dataset est déséquilibré : l'exactitude est dominée par
la classe majoritaire et cache l'échec sur la classe qui nous intéresse. Il faut regarder la
précision, le rappel et le F1 de la classe spam, ainsi que la matrice de confusion.

**2. Faux positif ou faux négatif : quelle erreur est la plus grave ? Quelle métrique surveiller ?**
- Faux positif (FP) : un message légitime classé spam, donc bloqué à tort. Gênant (message important
  manqué), mais l'utilisateur peut le retrouver.
- Faux négatif (FN) : une arnaque qui passe. C'est l'erreur la plus grave pour un filtre
  anti-arnaque, car l'utilisateur peut perdre de l'argent ou des données.

On surveille donc en priorité le **rappel (spam)**, sans laisser la **précision** s'effondrer
(trop de FP rendrait l'outil inutilisable). Le **F1** sert de compromis pour comparer les modèles.

## Git

Branches : `main`, `develop`, `feature/ml-training`, `feature/api` (Pull Requests vers `develop`).
