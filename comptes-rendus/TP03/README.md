# TP03 — Enregistrer modèles et artefacts dans MLflow

## Questions du compte rendu

### Question 1 — Trois éléments du dossier `model`

| Fichier | Utilité |
| --- | --- |
| `MLmodel` | Décrit le modèle : formats de chargement, métadonnées, signature si elle est enregistrée. |
| `requirements.txt` | Liste les dépendances Python et leurs versions. |
| `python_env.yaml` | Décrit l'environnement Python pour en recréer un compatible. |

Selon la configuration, on peut aussi trouver `conda.yaml` et des exemples d'entrée. Le modèle peut ainsi être chargé ailleurs sans deviner ses dépendances : c'est un ensemble documenté, pas un simple fichier sérialisé.

### Question 2 — Version et alias

Une **version** est un numéro attribué à chaque enregistrement d'un modèle dans le Model Registry (version 1, 2, 3...). Un **alias** est un nom symbolique pointant vers une version, par exemple `production`.

- Par version : `models:/fraude-tp1/1`
- Par alias : `models:/fraude-tp1@production`

Le service utilise l'alias pour changer de modèle sans toucher au code : on réaffecte l'alias puis on recharge le modèle. Le retour arrière est aussi simple.

### Question 3 — Expliquer une décision prise il y a six mois

Il faut retrouver : le Run ID MLflow, le nom et la version du modèle, les hyperparamètres, les métriques, la version du code, la version des données, la signature et les dépendances, ainsi que les artefacts d'évaluation (matrice de confusion).

Pour une prédiction individuelle, il faut aussi avoir journalisé à l'inférence : la date, les données d'entrée, la version exacte du modèle, le résultat, le score et le seuil. SHAP ou LIME aident ensuite à voir les variables déterminantes. Les données personnelles doivent respecter les règles de confidentialité. MLflow trace le modèle, mais ne journalise pas seul chaque prédiction du service.

### Question 4 — Commit Git et version des données en tags

Le commit identifie le code exact ; l'empreinte DVC identifie les données exactes. En les plaçant en tags MLflow, on peut retrouver le code, restaurer les données, comparer deux entraînements dans des conditions identiques et faciliter les audits.

Git versionne le code, DVC les données, MLflow les expériences et modèles : trois outils complémentaires pour une traçabilité complète.

### Question 5 — Intérêt de la signature du modèle pour l'API (TP10)

La signature est le contrat entre le modèle et ses utilisateurs : noms et types des entrées, format des sorties. Nos entrées sont :

| Variable | Description |
| --- | --- |
| `montant` | Montant de la transaction |
| `anciennete` | Ancienneté du client en mois |
| `freq_24h` | Transactions sur les dernières 24 h |
| `nuit` | Indicateur de transaction nocturne |

L'équipe API peut en déduire le schéma de validation, vérifier la présence et les types des champs et documenter le contrat. Au TP10, FastAPI et Pydantic s'en chargent. Il faut y ajouter des règles métier, par exemple `nuit` vaut 0 ou 1 : la signature ne remplace pas la validation métier.

## Conclusion

MLflow permet d'enregistrer, documenter et versionner modèles et artefacts. Le Model Registry, les alias, les signatures et les métadonnées facilitent le passage à la production avec traçabilité et reproductibilité.
