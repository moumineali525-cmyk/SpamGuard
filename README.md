
## Auteur

- MOUMOUN ALI  RC (travail individuel )


## Questions de compréhension — Intégration de l'API hébergée

**Auteurs :** [Votre Prénom NOM][cite: 19, 66]

1. **Pourquoi le reste du code (modèles, ViewModel, écrans) n'a pas eu besoin d'être modifié lors du passage de l'API locale à l'API hébergée ?**
   L'adresse du serveur est isolée dans `RetrofitClient`, tandis que les modèles (`ReponseAnalyse`, `EtatServeur`, `InfosModele`), `AnalyseRepository`, `AnalyseViewModel` et les `Activity` reposent sur le même contrat JSON et les mêmes abstractions[cite: 44, 45, 65, 66].

2. **Pourquoi l'adresse `10.0.2.2` fonctionnait-elle dans l'émulateur, mais pas sur un vrai téléphone ?**
   Dans l'émulateur Android, `10.0.2.2` est redirigé vers l'interface `localhost` de la machine hôte, alors que sur un téléphone physique `10.0.2.2` correspond à une adresse IP du réseau local et non au PC qui exécute l'API[cite: 45, 66].

3. **Quelle est la différence entre un appel qui arrive dans `onFailure` et une réponse `404` ou `422` qui arrive dans `onResponse` ?**
   `onFailure` survient lorsqu'aucune réponse HTTP complète n'a pu être obtenue (panne réseau, DNS introuvable, expiration du délai ou blocage de protocole), whereas `onResponse` est exécuté dès qu'une réponse HTTP revient du serveur, y compris avec un statut d'erreur comme `404` (route inexistante) ou `422` (données refusées à la validation)[cite: 39, 66].

4. **Pourquoi n'avez-vous plus besoin du fichier `network_security_config.xml` ?**
   L'API hébergée utilise `https://` (chiffrement TLS accepté par défaut par Android), contrairement au `http://` local qui nécessitait d'autoriser explicitement le trafic en clair (*cleartext*)[cite: 43, 66].



# SpamGuard

Détection de SMS frauduleux : modèle scikit-learn + API FastAPI + application Android
(TP Sup'Ptic, Licence 3, Développement des services et applications mobiles).

L'application Android ne contient aucune intelligence artificielle : elle envoie le texte d'un SMS
à l'API, qui répond avec un verdict (arnaque probable ou message fiable) et un pourcentage de confiance.

## Structure du dépôt

```
SpamGuard/
├── ml/data/SMSSpamCollection   dataset
├── ml/modele/                  généré par train.py (spam_model.joblib, metrics.json)
├── ml/train.py                 entraînement et évaluation
├── api/main.py                 API FastAPI
├── android/                    projet Android Studio (Java, MVVM, Retrofit)
├── captures/                   captures d'écran de l'application
├── REPONSES.md                 réponses aux questions de cours
├── requirements.txt
└── README.md
```

## 1. Entraîner le modèle

```bash
python -m venv .venv
.venv\Scripts\activate          # Windows
source .venv/bin/activate       # Linux / macOS
pip install -r requirements.txt
python ml/train.py
```

## 2. Lancer l'API

```bash
cd api
python -m uvicorn main:app --reload --host 0.0.0.0 --port 8000
# Documentation : http://localhost:8000/docs
```

| Méthode | URL            | Réponse                    |
|---------|----------------|----------------------------|
| GET     | /api/sante     | `{"statut": "ok"}`         |
| GET     | /api/modele    | métriques du modèle        |
| POST    | /api/analyser  | verdict, ou 422 + message  |

## 3. Lancer l'application

Ouvrir le dossier `android/` dans Android Studio, démarrer un émulateur, puis cliquer sur Run.
L'API doit tourner pendant l'utilisation : l'émulateur la joint à l'adresse `http://10.0.2.2:8000/`.

Architecture de l'application (Java, MVVM) : `ui` (MainActivity, HistoriqueActivity, ModeleActivity,
AnalyseAdapter), `viewmodel` (AnalyseViewModel), `data` (AnalyseRepository, Resultat), `network`
(ApiService, RetrofitClient), `model`.

## Résultats obtenus (jeu de test)

Dataset : 5 574 messages (86,6 % ham, 13,4 % spam). Séparation 80 % / 20 % stratifiée :
4 459 messages d'entraînement, 1 115 de test.

| Modèle                | Exactitude | Précision spam | Rappel spam | F1 spam |
|-----------------------|-----------:|---------------:|------------:|--------:|
| Naive Bayes           |      0,987 |          0,993 |       0,913 |   0,951 |
| Régression logistique |      0,983 |          0,939 |       0,933 |   0,936 |

Matrices de confusion (lignes = réalité, colonnes = prédiction) :

| Modèle                | VN  | FP | FN | VP  |
|-----------------------|----:|---:|---:|----:|
| Naive Bayes           | 965 |  1 | 13 | 136 |
| Régression logistique | 957 |  9 | 10 | 139 |

Modèle retenu : **Naive Bayes** (meilleur F1 sur la classe spam).

## Captures

| Analyse (arnaque) | Analyse (fiable) | Historique | Modèle |
|---|---|---|---|
| ![](captures/spam.png) | ![](captures/fiable.png) | ![](captures/historique.png) | ![](captures/modele.png) |

## Limites

Le dataset est en anglais : le modèle reconnaît mal les arnaques en français (voir `REPONSES.md`).
L'historique est conservé en mémoire seulement et disparaît à la fermeture de l'application.

## Données

Almeida, T. & Hidalgo, J. (2011). SMS Spam Collection [Dataset]. UCI Machine Learning Repository.
https://doi.org/10.24432/C5CC84 - licence CC BY 4.0

## Auteur

- MOUMOUN ALI (travail individuel : étudiant A et étudiant B)
