# TP01 — Découvrir la boîte à outils MLOps

## Questions du compte rendu

### Question 1 — Paramètre et métrique dans MLflow

Un **paramètre** est une valeur de configuration fixée avant l'entraînement : il règle le comportement de l'algorithme. Exemple avec notre Random Forest : `n_estimators=300` (nombre d'arbres) et `max_depth=12` (profondeur maximale).

Une **métrique** est une valeur numérique mesurée pendant ou après l'entraînement pour juger la qualité du modèle. Exemple : `f1_test=0.8636`, obtenu avec 300 arbres et une profondeur de 12.

MLflow enregistre les deux pour chaque exécution, ce qui permet de comparer les essais entre eux.

### Question 2 — Deux exécutions au F1 proche mais de durées différentes

Quand l'écart de F1 est négligeable et que les deux modèles respectent les exigences, je promeus l'exécution la plus rapide.

Ici, les configurations à 300 et 500 arbres donnent 0.8636 et 0.8669. Si celle à 300 arbres demande nettement moins de temps et de ressources, c'est le meilleur compromis. La décision doit aussi regarder la latence de prédiction, la mémoire consommée et la stabilité du modèle.

### Question 3 — Alias `production` plutôt que numéro de version

L'alias `production` désigne la version actuellement retenue, sans écrire de numéro dans le code. Le service charge par exemple `models:/fraude-tp1@production`.

Quand une nouvelle version est validée, on déplace simplement l'alias dans le Model Registry : le code ne change pas. Le service doit toutefois recharger le modèle pour prendre en compte la nouvelle version. Cela simplifie les mises à jour et le retour en arrière.

### Question 4 — Contenu du fichier `.dvc` et pourquoi Git ne suit pas le CSV

Le fichier `data/transactions.csv.dvc` est un petit fichier de métadonnées : empreinte MD5 du CSV, taille en octets, type d'empreinte et chemin du fichier suivi. Il ne contient pas les transactions elles-mêmes, qui sont dans le cache DVC (et éventuellement un stockage distant).

Git ne suit que ce fichier léger. Suivre le CSV directement ferait grossir le dépôt à chaque version et rendrait le clonage lourd. DVC gère les versions de données, Git garde la traçabilité.

### Question 5 — Deux informations à journaliser pour la reproductibilité

1. Le hash du commit Git (version exacte du code).
2. L'empreinte DVC (version exacte du jeu de données).

On peut aussi conserver les versions de Python et des bibliothèques, la graine aléatoire, les paramètres de découpage et la configuration de l'environnement.

## Conclusion

Ce TP présente les trois piliers du MLOps : suivi des expériences avec MLflow, versionnement des données et des modèles, et automatisation des entraînements. Ils améliorent la traçabilité, la reproductibilité et la maintenance des modèles.
