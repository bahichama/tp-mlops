# TP07 — Automatiser les workflows MLOps

## Questions du compte rendu

### Question 1 — Prefect, Node-RED et intégration continue

| Outil | Rôle | Exemple |
| --- | --- | --- |
| Prefect | Orchestration de workflows | Planifier et surveiller un pipeline de réentraînement |
| Node-RED | Automatisation graphique, événementielle | Surveiller une API et déclencher une alerte |
| CI (ex. GitHub Actions) | Vérification automatique du code | Lancer les tests après un commit |

Prefect gère l'ordre des tâches, la planification, les réessais, les états et les journaux. Node-RED relie des nœuds graphiques pour la surveillance, les requêtes HTTP et les notifications. La CI exécute tests, contrôles de qualité et construction d'image Docker. Elles sont complémentaires.

### Question 2 — Échec à 6 h un lundi

L'échec apparaît dans l'interface Prefect, mais sans alerte configurée l'équipe ne l'apprend pas tout de suite. Il faut donc des notifications automatiques. L'équipe doit retrouver : date et heure, nom du workflow, identifiant d'exécution, tâche fautive, message d'erreur, journaux, nombre de tentatives, configuration et versions.

Node-RED peut interroger l'API Prefect ou les services, et en cas d'échec envoyer un e-mail, un message Teams ou Slack, ou écrire dans `reports/alertes.log`. L'alerting doit éviter les notifications répétitives et signaler le retour à la normale.

### Question 3 — Deux réessais sur le pipeline, aucun sur la validation

Le pipeline peut échouer pour une cause temporaire (MLflow indisponible, erreur de connexion, surcharge) : deux réessais (trois tentatives au total) permettent de repasser sans intervention.

La validation vérifie le seuil de F1 : un score trop bas est un échec de décision, pas une panne. La relancer sur les mêmes résultats ne changerait rien. Il faut chercher la cause, modifier données ou configuration et réentraîner.

| Tâche | Réessais | Justification |
| --- | ---: | --- |
| Exécution du pipeline | 2 | Tolérer les erreurs temporaires |
| Validation du modèle | 0 | Décision déterministe, inutile de répéter |

### Question 4 — Bouton de réentraînement ouvert à tous

Risques : réentraînements non autorisés, consommation excessive de ressources, lancements simultanés, coûts, perturbation d'autres services, paramètres non validés, modèles inutiles enregistrés, voire mise en production non autorisée.

| Protection | Objectif |
| --- | --- |
| Authentification | Identifier qui déclenche |
| Autorisation par rôle | Réserver aux personnes habilitées |
| Limitation de fréquence | Éviter les déclenchements excessifs |
| Contrôle de concurrence | Empêcher plusieurs entraînements incompatibles |
| Validation des paramètres | Refuser les configurations invalides |
| Journalisation | Savoir qui a fait quoi et quand |
| Validation du modèle | Contrôler les performances avant promotion |
| Approbation de production | Pas de déploiement automatique non autorisé |

On sépare aussi le droit de lancer un entraînement du droit de promouvoir en production.

### Question 5 — L'incident de la règle `otherwise`

Le nœud Switch avait une règle pour la fraude (valeur 1), puis `otherwise` pour tout le reste, vu comme « normal ». Quand le service de prédiction est tombé, le nœud HTTP a envoyé un message d'erreur qui n'était pas 1 : il est parti dans `otherwise` et s'est affiché comme transaction normale. Une panne technique a été prise pour une absence de fraude.

| Condition | Traitement |
| --- | --- |
| Prédiction = 1 | Fraude |
| Prédiction = 0 | Normale |
| Autre valeur ou erreur HTTP | Erreur technique |

Correction : conditions explicites, nœud Catch, contrôle du code HTTP et du contenu. Leçon : toute surveillance doit distinguer résultat normal, résultat métier anormal et défaillance technique, et on teste aussi les scénarios d'échec.

### Question 6 — Flux dans une interface graphique ou fichier versionné

Avantages : simplicité, prototypage rapide, visualisation des liens, accessibilité aux non-programmeurs, démonstration facile, nombreuses intégrations. Risques : modifications sans historique Git, changements difficiles à identifier, plusieurs utilisateurs sur le même flux, paramètres dépendant de l'environnement, erreur de configuration immédiatement active, tests difficiles à automatiser.

L'export JSON (`nodered/flows.json`) versionné dans Git permet l'historique, la comparaison, la restauration, le partage et la réinstallation. Mais il ne règle pas tout : il faut aussi conserver versions de Node-RED, extensions et nœuds, paramètres, variables d'environnement, tests et procédures de déploiement. Les secrets ne vont jamais dans Git. Des règles de revue, de versionnement et de déploiement restent nécessaires.

### Question 7 — Un événement déclencheur autre qu'une date ou un clic

La **dégradation des performances du modèle en production** : dérive des données (data drift), évolution de la relation entre variables et cible (concept drift), hausse des fraudes non détectées, baisse du F1 ou du rappel, arrivée de nouvelles données étiquetées.

Détection : comparer régulièrement la distribution des données de production à celle de l'entraînement (PSI ou tests statistiques) et recalculer les métriques quand les vraies étiquettes arrivent.

```
Données de production -> Indicateurs de surveillance -> Détection de dérive/baisse
 -> Alerte -> Vérifier les données étiquetées -> Workflow Prefect -> Entraînement
 -> Validation -> Enregistrement MLflow -> Approbation avant déploiement
```

Node-RED détecte ou reçoit l'événement, Prefect orchestre. Une dérive ne signifie pas automatiquement un mauvais modèle : on analyse et on vérifie la qualité des nouvelles données, et on ne promeut le nouveau modèle que s'il passe la validation.

## Conclusion

Prefect planifie et supervise les pipelines, Node-RED gère automatisations et alertes événementielles, Git versionne les workflows et MLflow trace expériences et modèles. Ensemble ils donnent une chaîne MLOps plus fiable, reproductible, sécurisée et réactive aux incidents.
