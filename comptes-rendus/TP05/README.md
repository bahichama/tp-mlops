# TP05 — Explorer les plateformes AutoML et Low-code

## Questions du compte rendu

### Question 1 — kNN : CA 0,904 mais F1 0,478, puis 0,780 après normalisation

L'exactitude (CA) est la part de prédictions correctes. Comme les fraudes sont minoritaires, un modèle peut avoir une bonne exactitude en classant bien les transactions normales tout en détectant mal les fraudes. Le F1 de la classe positive (moyenne harmonique de précision et rappel) reflète mieux la détection de fraude.

| Configuration | Exactitude | F1 |
| --- | ---: | ---: |
| kNN avant normalisation | 0.904 | 0.478 |
| kNN après normalisation | non précisée | 0.780 |

kNN repose sur des distances. Sans normalisation, `montant`, aux valeurs bien plus grandes, domine le calcul. La normalisation met les variables à la même échelle et le modèle exploite mieux toutes les caractéristiques. Le F1 gagne 0.302 (30,2 points) : le prétraitement est essentiel pour les algorithmes à distance.

### Question 2 — Pourquoi « Replicable training » compte en MLOps

La forêt aléatoire utilise de l'aléatoire (choix des observations et variables). Sans graine fixe, deux entraînements identiques peuvent donner des scores différents. On ne peut alors plus reproduire une expérience, comparer objectivement des configurations, expliquer une variation, auditer ou valider une version avant déploiement.

| Outil | Réglage |
| --- | --- |
| Orange | Replicable training |
| KNIME | Graine aléatoire fixée dans les nœuds concernés |
| scikit-learn | `random_state=42` |
| FLAML | `seed=42` |

Il faut aussi fixer la graine du découpage, et versionner données, code et dépendances.

### Question 3 — 29 fraudes manquées contre 15 fausses alertes

| Erreur | Nombre | Conséquence |
| --- | ---: | --- |
| Faux négatifs | 29 | Fraudes non détectées |
| Faux positifs | 15 | Transactions légitimes signalées |

Souvent, les faux négatifs coûtent plus cher (perte financière directe), mais les faux positifs ont un coût aussi : blocages, clients mécontents, vérifications manuelles. Tout dépend des montants et des procédures de la banque.

Pour réduire les fraudes manquées, on abaisse le seuil de décision (par ex. de 0.50 à 0.35) : le rappel monte, mais les fausses alertes aussi. Le seuil se choisit sur les données de validation (précision, rappel, F1, matrice de confusion, coût métier). On peut aussi pondérer les classes à l'entraînement.

### Question 4 — Pourquoi `Number to String` dans KNIME

`fraude` vaut 0 ou 1, mais ce sont des catégories (0 normale, 1 fraude). Les nœuds de classification de KNIME exigent une cible catégorielle ; `Number to String` convertit la colonne.

| Outil | Opération |
| --- | --- |
| KNIME | `Number to String` sur `fraude` |
| Orange | `Edit Domain` : type catégoriel, définie comme cible |
| scikit-learn | Classifieur avec étiquettes 0 et 1 |

Si on l'oublie, la variable est vue comme continue : certains algorithmes de classification sont indisponibles ou incompatibles, et le problème peut être traité à tort comme une régression.

### Question 5 — AutoML KNIME contre FLAML

| Critère | KNIME AutoML | FLAML |
| --- | --- | --- |
| Interface | Graphique (nœuds) | Code Python |
| Algorithmes | Choisis parmi ceux autorisés | Parmi les estimateurs configurés |
| Hyperparamètres | Optimisés automatiquement | Optimisés automatiquement |
| Budget | Configuration du composant | `time_budget` |
| Trace | Workflow et résultats du composant | Fichier de log, MLflow si configuré |

L'automatisation couvre la comparaison d'algorithmes, la recherche d'hyperparamètres, l'évaluation et la sélection. Restent à notre charge : définir le problème métier, préparer et nettoyer les données, choisir la cible et la métrique, éviter les fuites, valider les résultats, contrôler équité et explicabilité, organiser le déploiement. FLAML garde son historique dans `reports/flaml.log` ; l'intégration MLflow complète la traçabilité.

### Question 6 — Versionner les fichiers Low-code et manques pour la production

| Fichier | Description | Versionnement |
| --- | --- | --- |
| `workflows/fraude-tp5.ows` | Workflow Orange | Git |
| `tp5-fraude.knwf` | Workflow KNIME exporté | Git si léger, sinon DVC |
| `models/fraude-gb.pkcls` | Modèle Orange sérialisé | DVC |

On associe workflows, version du dataset, paramètres et versions des outils ; MLflow peut garder métriques et artefacts.

Orange construit et exporte des modèles mais ne fournit pas de service de production : il faut charger le modèle en Python, créer une API, valider les entrées, sécuriser les requêtes et surveiller les performances. KNIME Analytics Platform exécute des workflows en local ; pour les exposer en services gérés, il existe KNIME Business Hub, ou on développe une infrastructure complémentaire. Le Low-code simplifie la conception, pas le déploiement, la sécurité et la supervision.

### Question 7 — Le Low-code est-il remis en cause ?

Non. Scores de référence :

| Approche | F1 |
| --- | ---: |
| Réglage manuel | 0.8669 |
| FLAML | 0.8636 |
| Orange — Gradient Boosting | 0.837 |
| KNIME | selon le modèle |

Manuel et FLAML offrent plus de personnalisation et d'intégration MLOps. Mais la performance n'est pas le seul critère, et les protocoles de découpage ne sont pas strictement identiques entre outils : on ne conclut pas à une supériorité définitive sans mêmes partitions et même protocole.

Le Low-code apporte prototypage rapide, accessibilité aux non-programmeurs, workflows lisibles et apprentissage facile.

| Public | Approche | Usage |
| --- | --- | --- |
| Étudiants débutants | Orange | Apprendre le ML |
| Analystes métier | Orange ou KNIME | Exploration, prototypage |
| Data Analysts | KNIME | Préparation et automatisation |
| Data Scientists | FLAML | Recherche automatisée et personnalisable |
| ML Engineers | Python, FLAML, MLflow | Industrialisation, déploiement |

Pour des systèmes de production complexes, Python et les outils MLOps donnent plus de contrôle.

## Conclusion

Orange facilite l'apprentissage, KNIME les workflows graphiques, FLAML la recherche automatisée en Python. Le choix dépend du F1, mais aussi de la reproductibilité, du coût, de l'explicabilité, du temps de développement et du déploiement. Les chiffres « de référence » viennent de l'énoncé et sont à distinguer des mesures locales.
