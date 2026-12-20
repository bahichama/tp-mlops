# TP06 — Créer et déployer un modèle via une plateforme AutoML

## Questions du compte rendu

### Question 1 — Stacked Ensemble et explication à un client

Un Stacked Ensemble combine les prédictions de plusieurs modèles de base (Random Forest, GBM, XGBoost, GLM...) grâce à un méta-modèle qui produit la prédiction finale.

```
Transaction -> Modèles de base -> Prédictions intermédiaires -> Méta-modèle -> Prédiction finale
```

Il peut améliorer la performance, mais rend l'explication individuelle plus difficile : on ne peut pas justifier une carte bloquée en regardant un seul arbre ou un seul coefficient. Il faut analyser la contribution des variables et l'influence de chaque modèle, avec des méthodes d'explicabilité compatibles (SHAP, LIME). Quand la transparence prime, un modèle plus simple, un peu moins performant, peut être préférable.

### Question 2 — `max_models`, `seed`, exclusion de Deep Learning, et `max_runtime_secs=60`

| Paramètre | Valeur | Utilité |
| --- | --- | --- |
| `max_models` | 10 | Limiter le nombre de modèles de base |
| `seed` | 42 | Fixer la graine aléatoire |
| `exclude_algos` | DeepLearning | Exclure un algorithme non reproductible par défaut |
| `sort_metric` | AUC | Classer les modèles par ROC AUC |

Un budget en nombre de modèles rend la recherche stable et comparable. Deep Learning ajoute de la variabilité et demande plus de ressources.

Avec `max_runtime_secs=60`, le nombre de modèles entraînés dépendrait de la puissance du processeur, de la mémoire et de la charge : deux machines avec le même script exploreraient des configurations différentes, donc une comparaison moins fiable. La reproductibilité dépend aussi des versions logicielles, des données et du matériel.

### Question 3 — Latence H2O environ 50 fois celle de FLAML

Chemin d'une requête H2O : client HTTP, API MLflow, client Python H2O, serveur H2O Java, Stacked Ensemble. Pour FLAML : client HTTP, API MLflow, modèle LightGBM chargé en Python.

L'écart vient des communications supplémentaires entre Python et le serveur H2O, de la conversion en H2OFrame, du transfert des résultats et de la complexité du Stacked Ensemble.

| Modèle | Latence médiane de référence |
| --- | ---: |
| H2O AutoML | 260 à 450 ms |
| FLAML | 6 à 8 ms |

Le rapport est un ordre de grandeur, pas une constante. Pour un paiement en temps réel, je choisirais **FLAML (LightGBM)**, si sa détection respecte les exigences métier : plus rapide et plus léger. Il faut vérifier aussi rappel, précision, latences p95/p99 et stabilité sous charge.

### Question 4 — `Object ... not found` à l'étape 7

Le modèle n'est plus en mémoire du serveur H2O. MLflow charge le modèle dans le serveur H2O ; quand celui-ci redémarre, ses objets en mémoire disparaissent. Le service MLflow répond encore, mais sa référence au modèle n'est plus valide : il dépend donc de H2O. Le service FLAML, indépendant, n'est pas touché.

Détection automatique : surveiller le serveur H2O, contrôler la disponibilité du service MLflow, envoyer une requête de prédiction de test, vérifier le code HTTP **et** le contenu de la réponse, puis alerter. Au TP07, Prefect peut orchestrer ces vérifications et Node-RED envoyer des requêtes périodiques et notifier. Un simple test de disponibilité HTTP ne suffit pas. Pour rétablir : recharger le modèle dans H2O, par exemple en redémarrant le service MLflow.

### Question 5 — Quel modèle déployer ?

| Critère | Random Forest manuel | H2O AutoML | FLAML |
| --- | --- | --- | --- |
| F1 | 0.8669 | 0.8464 | 0.8359 |
| Modèle | Random Forest | Stacked Ensemble | LightGBM |
| Taille indicative | 7.8 Mo | 4.7 Mo | 44 Ko |
| Dépendances | Python | Python + serveur H2O Java | Python |
| Complexité du service | Modérée | Élevée | Faible |
| Explicabilité | SHAP, LIME | Plus complexe | SHAP |

Au-delà du F1, on regarde latence, débit, mémoire, taille, coût des erreurs, disponibilité, maintenance, dépendances, sécurité, explicabilité et reproductibilité. Pour un service bancaire temps réel, je privilégierais FLAML/LightGBM (léger, sans serveur H2O), à condition que la détection soit suffisante. Le Random Forest reste un bon candidat grâce à son F1. Il faut comparer latences et performances métier sur un protocole identique. Les tailles sont celles de l'énoncé et correspondent à des formats d'export différents.

### Question 6 — Reconstruire le modèle H2O dans deux ans

| Élément | À conserver |
| --- | --- |
| Code | `src/h2o_automl.py` et commit Git |
| Données | Version exacte du dataset (DVC) |
| Configuration | Paramètres AutoML |
| Graine | `seed=42` |
| Découpage | `test_size=0.25`, `random_state=42` |
| Budget | `max_models=10` |
| Exclusions | DeepLearning |
| Métrique | AUC |
| Environnement | Versions exactes de Python, H2O et Java |
| Dépendances | `requirements.txt` et fichiers d'environnement |
| Modèle | Artefacts enregistrés dans MLflow |
| Expérience | Run ID, métriques, métadonnées |

On peut ajouter la version de l'OS, la configuration du serveur H2O, le leaderboard AutoML et les modèles composant le Stacked Ensemble. Une image Docker versionnée aide à recréer l'environnement. Le format binaire H2O dépend de sa version : conserver les versions exactes de H2O et Java. Pour retrouver *le* modèle, garder son artefact original ; pour en réentraîner un identique, garder données, graines, code et paramètres (l'identité parfaite n'est pas garantie si l'exécution change).

## Conclusion

Ce TP compare H2O et FLAML, de l'entraînement au déploiement derrière un service. H2O offre une plateforme complète avec ensembles de modèles ; FLAML est plus léger et adapté à la faible latence. MLflow assure suivi, enregistrement et mise à disposition. Le choix final tient compte de la performance, des ressources, de l'architecture, de la reproductibilité et du besoin métier.
