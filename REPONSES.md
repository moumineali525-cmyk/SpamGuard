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
