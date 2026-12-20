# Travaux pratiques MLOps

## Présentation

Ce dépôt rassemble mes travaux pratiques du module **MLOps et déploiement d'applications intelligentes**. Ils suivent tout le cycle de vie d'un modèle de détection de fraude bancaire : suivi des expériences, versionnement, automatisation, explicabilité, conteneurisation, déploiement et sécurisation.

## Informations académiques

- **Étudiant(e) :** [Ton nom et prénom]
- **Établissement :** [Ton école]
- **Classe :** [Ta classe]
- **Module :** MLOps et déploiement d'applications intelligentes
- **Année universitaire :** [20XX-20XX]

## Comptes rendus

Le dépôt contient [X] travaux pratiques (TP01 à TP11, plus le TP04 bis), chacun avec son compte rendu répondant aux questions de l'énoncé.

| TP | Sujet | Compte rendu |
|---|---|---|
| TP01 | Découverte des outils MLOps | [Voir](https://github.com/TON-PSEUDO/TON-DEPOT/blob/main/comptes-rendus/TP01/README.md) |
| TP02 | Pipeline MLOps | [Voir](https://github.com/TON-PSEUDO/TON-DEPOT/blob/main/comptes-rendus/TP02/README.md) |
| TP03 | MLflow et Model Registry | [Voir](https://github.com/TON-PSEUDO/TON-DEPOT/blob/main/comptes-rendus/TP03/README.md) |
| TP04 | Versionnement des données avec DVC | [Voir](https://github.com/TON-PSEUDO/TON-DEPOT/blob/main/comptes-rendus/TP04/README.md) |
| TP04 bis | Git et équivalents DVC | [Voir](https://github.com/TON-PSEUDO/TON-DEPOT/blob/main/comptes-rendus/TP04bis/README.md) |
| TP05 | AutoML et Low-code (Orange, KNIME, FLAML) | [Voir](https://github.com/TON-PSEUDO/TON-DEPOT/blob/main/comptes-rendus/TP05/README.md) |
| TP06 | H2O AutoML et FLAML | [Voir](https://github.com/TON-PSEUDO/TON-DEPOT/blob/main/comptes-rendus/TP06/README.md) |
| TP07 | Automatisation avec Prefect et Node-RED | [Voir](https://github.com/TON-PSEUDO/TON-DEPOT/blob/main/comptes-rendus/TP07/README.md) |
| TP08 | Explicabilité (SHAP, LIME, InterpretML) | [Voir](https://github.com/TON-PSEUDO/TON-DEPOT/blob/main/comptes-rendus/TP08/README.md) |
| TP09 | Docker et Kubernetes | [Voir](https://github.com/TON-PSEUDO/TON-DEPOT/blob/main/comptes-rendus/TP09/README.md) |
| TP10 | Déploiement et sécurité d'une API REST | [Voir](https://github.com/TON-PSEUDO/TON-DEPOT/blob/main/comptes-rendus/TP10/README.md) |
| TP11 | Applications web et mobiles | [Voir](https://github.com/TON-PSEUDO/TON-DEPOT/blob/main/comptes-rendus/TP11/README.md) |

## Technologies utilisées

- **Modélisation :** Python, scikit-learn
- **Versionnement :** Git, DVC
- **Suivi des expériences :** MLflow
- **Low-code / AutoML :** Orange, KNIME, H2O AutoML, FLAML
- **Automatisation :** Prefect, Node-RED
- **Explicabilité :** SHAP, LIME, InterpretML
- **Déploiement :** Docker, Kubernetes (kind), kubectl
- **API et applications :** FastAPI, Flask, Django, Pydantic
- **Mobile :** Flutter, React Native

## Organisation du dépôt

| Dossier | Contenu |
|---|---|
| `comptes-rendus/` | Réponses aux questions de chaque TP |
| `data/` | Données synthétiques et références DVC |
| `src/` | Scripts Python des TP |
| `models/` | Modèles et workflows exportés |
| `reports/` | Mesures, graphiques et résultats |
| `workflows/` | Workflows Low-code (Orange, KNIME) |
| `nodered/` | Flux d'automatisation Node-RED |
| `fraude-api/` | TP09 : Docker et Kubernetes |
| `tp10-api/` | TP10 : API et sécurité |
| `tp11-projet/` | TP11 : applications web et mobiles |

## Installation et exécution

Chaque TP a ses propres instructions dans son compte rendu et dans le README du projet concerné.

Ce dépôt ne contient pas les environnements virtuels, les caches, les secrets ni les dépendances téléchargées. Il faut réinstaller les dépendances à partir des fichiers de configuration de chaque TP (`requirements.txt`, `Dockerfile`, etc.).

> ⚠️ Les services du TP10 volontairement vulnérables sont des démonstrations pédagogiques. À lancer uniquement dans un environnement de test isolé.

## Conclusion

Ces travaux couvrent le cycle de vie complet d'un modèle de Machine Learning : préparation des données, entraînement, suivi des expériences, versionnement, automatisation, explicabilité, déploiement, sécurisation et intégration dans des applications.
