# TP08 — Appliquer des techniques XAI

## Questions du compte rendu

### Question 1 — Phrase pour Mme Benali et contrefactuel

Transaction de Mme Benali : montant 1800 MAD, ancienneté 30 mois, 4 transactions sur 24 h, nuit = 1. Le Random Forest donne un score de fraude de 0.8899. Décomposition SHAP :

| Élément | Contribution |
| --- | ---: |
| Valeur de base | 0.1153 |
| Nuit | +0.3677 |
| Montant | +0.3555 |
| Ancienneté | +0.0798 |
| Fréquence 24 h | -0.0284 |
| Score final | 0.8899 |

Phrase pour la cliente : « Votre transaction a été signalée pour vérification, principalement à cause de son montant élevé et de son caractère nocturne. Ce signalement ne signifie pas que vous avez commis une fraude. »

| Situation hypothétique | Score |
| --- | ---: |
| Situation initiale | 0.890 |
| Même transaction de jour | 0.098 |
| Montant ramené à 530 MAD | 0.415 |
| Ancienneté portée à 92 mois | 0.397 |

Le contrefactuel le plus actionnable est de faire le même paiement **de jour**, si possible. C'est une simulation du modèle, pas une garantie d'autorisation. « Ayez 92 mois d'ancienneté » n'est pas réaliste : elle ne peut pas changer cela immédiatement. Une bonne explication client est compréhensible, fidèle au modèle, réaliste et actionnable.

### Question 2 — MDI, permutation et SHAP global

| Variable | MDI | Permutation | SHAP global |
| --- | ---: | ---: | ---: |
| montant | 0.480 | 0.591 | 0.1155 |
| anciennete | 0.236 | 0.263 | 0.0578 |
| freq_24h | 0.191 | 0.265 | 0.0555 |
| nuit | 0.093 | 0.193 | 0.0572 |

Classements : MDI : montant, anciennete, freq_24h, nuit. Permutation : montant, freq_24h, anciennete, nuit. SHAP : montant, anciennete, nuit, freq_24h. Tous placent `montant` en tête, mais le reste diffère.

MDI mesure la baisse d'impureté due aux divisions utilisant la variable ; la permutation mesure la perte de performance quand on la mélange ; SHAP global est la moyenne des contributions absolues. `nuit` n'a que deux valeurs, alors que `montant` offre de nombreux points de séparation : MDI favorise les variables continues et sous-estime `nuit` (0.093), alors que la permutation montre que lui retirer son information fait nettement baisser le F1 (0.193). Les unités diffèrent, donc 0.093 et 0.193 ne sont pas directement comparables : mieux vaut combiner plusieurs méthodes.

### Question 3 — Stabilité de LIME

LIME génère des observations artificielles autour de la transaction : les contributions varient selon la graine et le nombre de voisins.

| Variable | Stabilité observée |
| --- | --- |
| montant | Contribution positive stable |
| nuit | Contribution positive stable |
| anciennete | Peut changer de signe avec 500 voisins (de -0.007 à +0.060) |
| freq_24h | Peut changer de signe avec 2000 voisins (de -0.037 à +0.012) |

Règle avant de communiquer à un client : répéter LIME avec plusieurs graines, comparer plusieurs tailles de voisinage, vérifier la stabilité des signes, contrôler la fidélité, comparer avec SHAP, et ne communiquer que les facteurs robustes. Pour Mme Benali, ce sont le montant et la nuit.

### Question 4 — La fuite de données

La fuite est révélée par l'importance anormale de `statut_enquete` (0.754 en permutation).

| Modèle | F1 |
| --- | ---: |
| Initial | 0.8636 |
| Avec fuite | 0.9323 |

Cette variable n'existe qu'après l'enquête bancaire, donc pas au moment de décider, et elle est liée à la cible : le modèle utilise indirectement la réponse. Un bond brutal du F1 (0.93) doit alerter et se justifier. Ce n'est pas une preuve en soi, mais un signal à examiner. Prévention : vérifier la provenance et la disponibilité de chaque variable à la prédiction, exclure les informations postérieures, examiner les importances et utiliser un protocole d'évaluation adapté.

### Question 5 — Logistique avec `log(montant)` ou forêt ?

| Modèle | F1 |
| --- | ---: |
| Random Forest | 0.8636 |
| Régression logistique avec log(montant) | 0.8593 |

L'écart est de 0.0043 (0,43 point). La régression logistique est plus simple, ses coefficients sont interprétables, elle est plus facile à maintenir et à auditer, et le log rend mieux la distribution du montant. Pour un système bancaire sensible, je la préférerais si elle respecte les exigences de rappel, précision, calibration et équité : un si petit écart ne justifie pas un modèle plus complexe. La décision finale demande de comparer les coûts d'erreur sur les mêmes données. Le modèle devrait aussi signaler les transactions à vérifier plutôt que bloquer définitivement sans contrôle.

### Question 6 — Équité : fausses alertes du groupe B

Les groupes A et B sont fictifs. Même si `groupe` n'est pas utilisé, l'ancienneté sert de variable proxy : le groupe B compte plus de clients récents, et le modèle utilise l'ancienneté pour estimer le risque.

| Groupe | Fausses alertes | Rappel |
| --- | ---: | ---: |
| A | 1.08 % | 84.62 % |
| B | 2.13 % | 85.51 % |

2.13 / 1.08 = 1.97 : les clients honnêtes du groupe B subissent environ deux fois plus de fausses alertes. Je choisirais le **False Positive Rate** (FPR = FP / (FP + TN)), qui mesure la part de transactions légitimes à tort signalées, pertinent quand les fausses alertes pénalisent les clients honnêtes. On peut compléter par l'Equalized Odds (FPR et TPR comparés entre groupes). Ne pas utiliser une variable sensible ne garantit pas l'équité.

### Question 7 — Comparer des explications d'outils différents

Orange encode `nuit` en deux colonnes (`nuit=0`, `nuit=1`) : il faut regrouper leurs contributions (environ +0.18 et +0.17, soit +0.35 à +0.36). H2O XGBoost donne des log-cotes :

| Élément | Contribution (log-cotes) |
| --- | ---: |
| Valeur de base | -2.463 |
| montant | +3.023 |
| anciennete | +0.456 |
| freq_24h | -0.723 |
| nuit | +3.384 |

Somme : -2.463 + 3.023 + 0.456 - 0.723 + 3.384 = 3.677. Avec la sigmoïde, P = 1 / (1 + exp(-3.677)) ≈ 0.975.

Pour comparer honnêtement : même observation, même classe cible, mêmes unités, regrouper les variables encodées, tenir compte des valeurs de base, distinguer explications additives et approximations locales, comparer directions et classements, et tenir compte des différences de modèle. On ne compare pas +0.36 (probabilité) à +3.384 (log-cotes). La sigmoïde s'applique à la somme, pas à chaque contribution.

### Question 8 — Garde-fou par concentration de l'importance

Le deuxième garde-fou calcule : part = importance maximale / somme des importances positives.

| Variable | Importance |
| --- | ---: |
| statut_enquete | 0.754 |
| montant | 0.285 |
| nuit | 0.056 |
| anciennete | 0.046 |
| freq_24h | 0.045 |

Somme = 1.186, donc part = 0.754 / 1.186 = 0.63575, soit environ **63.6 %**. Le seuil est de 60 % : le contrôle détecte la fuite même si la colonne s'appelait `montant_verifie`. Le premier garde-fou (liste blanche : montant, anciennete, freq_24h, nuit) la rejetterait déjà, puisqu'elle n'y figure pas ; si on l'y ajoutait par erreur, le second la signalerait quand même. Ces deux contrôles sont complémentaires mais ne garantissent pas l'absence de toute fuite.

### Question 9 — Reconstituer la décision de Mme Benali dans six mois

| Élément | Utilité |
| --- | --- |
| Données d'entrée | Retrouver la transaction |
| Version du modèle, Run ID MLflow | Identifier le modèle et l'expérience |
| Commit Git, empreinte DVC | Retrouver code et données |
| Hyperparamètres, dépendances | Recréer la configuration et l'environnement |
| Score et seuil de décision | Expliquer la classification |
| Contributions SHAP, explications LIME | Identifier les facteurs de la décision |
| `MODEL_CARD.md` | Performances, limites, usages prévus |
| Journaux Prefect | Résultats des contrôles d'explicabilité |

Artefacts produits : `reports/shap_global.png`, `shap_benali.png`, `shap_montant.png`, `pdp_ice.png`, `monotonie.png`, `h2o_shap.png`. Il faut aussi garder paramètres et versions des outils XAI, données de référence et graines. Les décisions individuelles se conservent dans un système sécurisé respectant la confidentialité ; MLflow journalise les artefacts du modèle, mais le service d'inférence doit lui-même enregistrer ce qui trace chaque décision.

## Synthèse — même dossier, cinq outils

| Outil | Score | Deux facteurs principaux | Forme | Nature | Code |
| --- | ---: | --- | --- | --- | --- |
| Random Forest + SHAP | 0.890 | Nuit, montant | Contributions en probabilité | Additive exacte | Python |
| Random Forest + LIME | 0.890 | Montant, nuit | Règles locales | Approximative | Python |
| EBM / InterpretML | 0.984 | Montant, nuit | Log-cotes | Additive exacte | Python |
| Orange Explain | 0.910 | Montant, nuit | Contributions en probabilité | Selon l'explainer | Low-code |
| H2O XGBoost | 0.975 | Nuit, montant | Log-cotes | Additive exacte (sortie brute) | Python + H2O |

Les outils s'accordent sur le montant et le caractère nocturne, sans que leurs valeurs soient interchangeables.

## Conclusion

La performance ne suffit pas à garantir la fiabilité d'un modèle. Les techniques XAI aident à comprendre les prédictions, détecter des fuites, analyser l'équité et communiquer les décisions. SHAP, LIME, Orange, H2O et InterpretML se complètent ; avec MLflow et Prefect on conserve et automatise les contrôles avant production. Les valeurs « de référence » viennent de l'énoncé et ne sont pas de nouvelles mesures.
