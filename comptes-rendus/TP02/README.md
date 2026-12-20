# TP02 — Construire un pipeline MLOps simple

## Questions du compte rendu

### Question 1 — Pourquoi l'entraînement ne refait pas le découpage train/test

Le découpage est fait une seule fois dans une étape de préparation. Ainsi, tous les entraînements utilisent les mêmes données d'entraînement et de test, et leurs scores restent comparables.

Si chaque entraînement redécoupait, les modèles seraient évalués sur des observations différentes. Séparer les étapes limite aussi les fuites de données, aide la reproductibilité et évite de refaire la préparation inutilement.

### Question 2 — Exécutions parent et enfants

L'exécution parent représente le pipeline complet ; chaque enfant représente une étape (préparation, entraînement, évaluation). On peut ainsi :

- voir les étapes distinctement ;
- retrouver les paramètres et métriques de chaque étape ;
- localiser plus vite l'origine d'une erreur ;
- comparer plusieurs exécutions complètes ;
- mieux tracer les expérimentations.

Une exécution unique mélangerait tout et rendrait l'analyse confuse.

### Question 3 — Choisir le seuil de validation (0,82)

Dans un vrai projet, le seuil se fixe selon les besoins métier, un modèle de référence et le coût des erreurs. Pour la fraude, on regarde le coût des fraudes non détectées, celui des fausses alertes, la précision et le rappel, le F1 d'un modèle de référence et les contraintes de l'entreprise.

Il se détermine sur les données de validation et se fixe avant l'évaluation finale sur le test. Le 0,82 du TP est un critère pédagogique sur le F1, pas un seuil universel ni un seuil de probabilité.

### Question 4 — `params.yaml` différents et non versionnés

Les deux étudiants peuvent obtenir des modèles et des scores différents sans savoir pourquoi. Sans versionnement, on ne peut plus reproduire une expérience, retrouver d'anciens paramètres, comparer correctement ni identifier la modification responsable d'un écart.

La solution : versionner `params.yaml` avec Git et journaliser les paramètres dans MLflow à chaque exécution.

### Question 5 — Étape la plus coûteuse sur un vrai jeu de données

C'est souvent l'entraînement, surtout avec de gros volumes ou plusieurs configurations. Selon le projet, la collecte et la préparation des données peuvent aussi peser lourd.

Conséquences : séparer les étapes, réutiliser les données intermédiaires, ne pas relancer ce qui n'a pas changé, surveiller le temps et les ressources, utiliser du cache et de l'orchestration. DVC ne rejoue que les étapes dont les dépendances ou paramètres ont changé.

### Question 6 — Effet de `stratify=df['fraude']` sur le F1

Non, le modèle n'est pas forcément devenu moins bon. La stratification change la composition des jeux d'entraînement et de test pour garder la même proportion de fraudes que dans les données d'origine. Les deux F1 sont donc calculés sur des jeux de test différents.

| Découpage | F1 de référence |
| --- | ---: |
| Sans stratification | 0.8636 |
| Avec stratification | 0.7849 |

L'écart est de 0.0787 (7,87 points). Le F1 est la moyenne harmonique de la précision et du rappel sur un jeu de test donné, donc il dépend de ce jeu. La stratification est plus fidèle à la réalité d'un problème déséquilibré comme la fraude. Pour comparer deux modèles, il faut le même protocole d'évaluation, idéalement les mêmes données de test ou les mêmes partitions de validation croisée.

## Conclusion

Ce TP montre l'intérêt d'un pipeline reproductible : étapes séparées, paramètres versionnés et suivi MLflow améliorent fiabilité, traçabilité et maintenance.
