# Réponses aux questions de cours et tests — SpamGuard

## Partie 3 — Questions de cours

### Étape 1 : Exactitude et métriques sur un dataset déséquilibré
1. **Exactitude d'un modèle qui répond toujours `ham` :** sur le dataset `SMSSpamCollection` (environ 87 % de `ham` et 13 % de `spam`), un modèle qui prédit toujours `ham` aurait une exactitude d'environ **87 %**[cite: 30, 38]. L'exactitude seule est trompeuse car elle est tirée vers le haut par la classe majoritaire (`ham`) et masque complètement le fait que 100 % des messages frauduleux passent à travers[cite: 38].
2. **Erreur la plus grave et métrique prioritaire :** pour un filtre anti-arnaque, un **faux négatif** (une arnaque classée à tort comme `ham` et délivrée à l'utilisateur) est particulièrement dangereux car il expose la personne à une fraude financière ou à un vol de données, tandis qu'un **faux positif** bloque un message légitime[cite: 38]. Il faut surveiller en priorité le **rappel spam** (capacité à détecter un maximum de vraies arnaques) tout en maintenant une **précision spam** et un **score F1** équilibrés afin de ne pas bloquer trop de messages normaux[cite: 36, 38].

### Étape 5 : Cycle de vie de l'historique en mémoire
* **Que devient l'historique à la fermeture puis réouverture complète de l'application ?** L'historique est vidé (perdu)[cite: 18, 47].
* **Pourquoi ?** `AnalyseRepository` conserve la liste des `Analyse` dans un `MutableLiveData` en mémoire vive (`RAM`) au sein d'un singleton applicatif ; lorsque le processus Android est arrêté et relancé, la mémoire de l'application est réinitialisée[cite: 6, 18, 47].
* **Comment le conserver ?** En persistant les analyses sur le disque local via **SQLite** ou **Room** (comme dans le TP *Carnet de Personnes*), en rechargeant les entrées enregistrées au démarrage du `Repository` et en synchronisant les opérations d'ajout/suppression avec la base locale[cite: 18, 22].

### Étape 4 : Test d'un SMS d'arnaque en français
Le modèle ayant été entraîné sur le dataset `SMSSpamCollection` composé de SMS en anglais, un SMS d'arnaque rédigé en français (par exemple annonçant un gain fictif ou demandant un code de vérification/Mobile Money) obtient souvent une probabilité de spam plus faible ou instable par rapport à un message d'arnaque en anglais[cite: 23, 30, 31]. Cela s'explique par l'absence de vocabulaire et de tournures françaises fréquentes dans la vectorisation TF-IDF apprise à l'entraînement, ce qui illustre la limite linguistique du modèle et l'intérêt d'enrichir les données avec des exemples locaux en français[cite: 23, 31, 36].

---

## Partie Finale — Partie A : Exploration de l'API hébergée (`https://spamguard.sikapal.org`)

| Méthode | URL | Corps envoyé (JSON) | Code HTTP reçu | Réponse (JSON) |
| :--- | :--- | :--- | :--- | :--- |
| `GET` | `/api/sante` | *(aucun)* | `200` | `{"statut":"ok"}` |
| `GET` | `/api/modele` | *(aucun)* | `200` | `{"algorithme":"...","exactitude":...,"precision_spam":...,"rappel_spam":...,"fl_spam":...,"nb_entrainement":...,"nb_test":...,"date_entrainement":"..."}` |
| `POST` | `/api/analyser` | `{"texte":"Congratulations! You won a free iPhone. Click here to claim"}` | `200` | `{"spam":true,"label":"spam","probabilite_spam":...}` |
| `POST` | `/api/analyser` | `{"texte":""}` | `422` | `{"status":422,"message":"Le texte doit contenir entre 1 et 1000 caractères."}` |

* **Interface Java décrivant les appels :** `ApiService` (`com.supptic.spamguard.network.ApiService`)[cite: 45, 64].
* **Classe Java correspondant à la réponse de `/api/analyser` :** `ReponseAnalyse` (`com.supptic.spamguard.model.ReponseAnalyse`)[cite: 44, 64].

---

## Partie Finale — Partie D : Erreurs réseau observées

| # | Situation provoquée | Méthode appelée | Message ou exception obtenue | Explication en une phrase |
| :- | :--- | :--- | :--- | :--- |
| 1 | Téléphone en mode avion | `onFailure` | `UnknownHostException` / `ConnectException` *(à vérifier sur votre téléphone)* | Aucune interface réseau n'est active sur le téléphone pour acheminer la requête HTTP. |
| 2 | Faute de frappe dans le nom de domaine | `onFailure` | `UnknownHostException` *(à vérifier dans Logcat)* | Le résolveur DNS ne trouve pas d'adresse IP associée au nom de domaine erroné[cite: 66]. |
| 3 | URL en `http://` au lieu de `https://` | `onFailure` | `UnknownServiceException` *(à vérifier dans Logcat)* | Android bloque par défaut le trafic HTTP non chiffré lorsqu'aucune configuration *cleartext* n'est déclarée[cite: 43, 66]. |
| 4 | Chemin erroné dans `ApiService` (`api/sant`) | `onResponse` | `Erreur 404` *(à vérifier dans l'app/réponse)* | La requête a bien atteint le serveur HTTP, mais aucune route ne correspond à `api/sant`[cite: 66]. |
| 5 | Texte uniquement d'espaces envoyé sans vérification côté app | `onResponse` | `Le texte doit contenir entre 1 et 1000 caractères.` (`422`) | Le serveur a reçu la requête mais a rejeté le texte devenu vide après suppression des espaces[cite: 39, 66]. |

# Réponses aux questions de cours
## Étape 1 : évaluation du modèle

**1. Un « modèle » qui répond toujours ham : quelle exactitude ? Pourquoi l'exactitude seule est trompeuse ?**

Le dataset contient 4 827 ham sur 5 574 messages, soit environ 86,6 %. Un modèle qui répond toujours
« ham » aurait donc environ 87 % d'exactitude sans détecter aucune arnaque (rappel spam = 0). Le dataset
est déséquilibré : l'exactitude est dominée par la classe majoritaire et cache l'échec sur la classe qui
nous intéresse. Il faut regarder la précision, le rappel et le F1 de la classe spam, et la matrice de
confusion. Nos modèles (exactitude 0,987 et 0,983) font nettement mieux que ce modèle naïf.

**2. Faux positif ou faux négatif : quelle erreur est la plus grave ? Quelle métrique surveiller ?**

- Faux positif : un message légitime classé spam, donc bloqué à tort. Gênant, mais récupérable.
- Faux négatif : une arnaque qui passe. C'est l'erreur la plus grave pour un filtre anti-arnaque, car
  l'utilisateur peut perdre de l'argent ou des données.

On surveille donc en priorité le **rappel (spam)**, sans laisser la **précision** s'effondrer. Sur nos
résultats, Naive Bayes laisse passer 13 arnaques (rappel 0,913) contre 10 pour la régression logistique
(rappel 0,933), mais bloque 1 message légitime contre 9. Le F1 sert de compromis : il a départagé les
deux modèles en faveur de Naive Bayes.

## Étape 5 : historique

**3. Fermez complètement l'application puis rouvrez-la. Que devient l'historique ? Pourquoi ? Comment le conserver ?**

L'historique est **perdu**. Il est stocké dans une liste en mémoire (un `LiveData` du
`AnalyseRepository`, qui est un singleton). Quand l'application est fermée, le processus est détruit
et la mémoire est libérée : la liste disparaît, et le singleton est recréé vide au prochain démarrage.

Pour le conserver, il faut le **persister** sur le téléphone : une base de données SQLite avec Room
(comme dans le TP « Carnet de Personnes »), ou à défaut SharedPreferences ou un fichier. Le Repository
enregistrerait chaque analyse dans la base et relirait la liste au démarrage ; l'interface
(ViewModel et écran) n'aurait pas à changer, grâce à l'architecture MVVM.

## Étape 4 : test d'un SMS d'arnaque en français

Message testé : « Félicitations ! Vous avez gagné 500000 FCFA. Envoyez votre code PIN pour recevoir votre prix. »

Résultat : **[À COMPLÉTER : verdict « Arnaque probable » ou « Message fiable »]**, avec une confiance de
**[À COMPLÉTER : pourcentage affiché]**.

Explication : le modèle a été entraîné uniquement sur des SMS en anglais. TF-IDF compte les mots vus à
l'entraînement (par exemple « prize », « claim », « call », « free ») ; les mots français comme
« félicitations », « gagné » ou « prix » lui sont inconnus et sont ignorés. Le modèle ne dispose donc
que de très peu d'indices pour juger un message en français, et ses résultats ne sont pas fiables dans
cette langue, ce qui est une limite importante pour des utilisateurs francophones.

Pistes d'amélioration : compléter le dataset avec des SMS d'arnaque en français (et de mobile money
locaux, comme le suggère le sujet AntiArnaque), réentraîner le modèle, ou utiliser un modèle
multilingue.
