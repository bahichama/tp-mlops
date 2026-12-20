# TP04 — Versionnement des données avec DVC

## Questions du compte rendu

### Question 1 — Pourquoi `.git` ne rétrécit pas après suppression du gros fichier

Git garde tout l'historique. Quand un gros fichier est ajouté puis supprimé dans un nouveau commit, il disparaît du répertoire de travail, mais ses anciennes versions restent dans les objets du dossier `.git`.

Pour l'enlever vraiment, il faudrait réécrire les commits concernés puis nettoyer les objets inutiles, avec prudence sur un dépôt partagé. DVC évite le problème : les gros fichiers restent hors de l'historique Git, seules leurs métadonnées sont versionnées.

### Question 2 — Contenu du `.dvc` et emplacement réel des données

`data/transactions.csv.dvc` contient l'empreinte MD5, la taille, le type d'empreinte et le chemin du fichier. Git versionne ce fichier, pas le CSV.

Les données sont dans le répertoire de travail et le cache local de DVC, et peuvent être envoyées vers un stockage distant avec `dvc push`. Sous Windows, nous avons configuré un stockage local dans `C:\dvcstore`.

| Commande | Rôle |
| --- | --- |
| `dvc add` | Mettre un fichier sous suivi DVC |
| `dvc push` | Envoyer les données vers le stockage distant |
| `dvc pull` | Récupérer les données depuis ce stockage |
| `dvc checkout` | Restaurer les données selon les métadonnées courantes |

### Question 3 — `git checkout v1` sans `dvc checkout`

On se retrouve avec le code de la v1 mais les données d'une autre version. Conséquences possibles : résultats incohérents, performances différentes, erreurs de structure des données, expériences impossibles à reproduire, entraînement sur un dataset inattendu.

Procédure correcte :

```
git checkout v1
dvc checkout
```

Si les données manquent dans le cache local, ajouter `dvc pull`.

### Question 4 — Pourquoi la préparation n'est pas rejouée si seul `max_depth` change

DVC construit un graphe de dépendances. `dvc.yaml` décrit commandes, dépendances, paramètres et sorties de chaque étape ; `dvc.lock` mémorise l'état de la dernière exécution.

Modifier `max_depth` n'affecte que l'entraînement : les données sources et les paramètres de préparation sont inchangés. `dvc repro` réutilise donc les données préparées et ne relance que l'entraînement et les étapes qui en dépendent. Avantages : gain de temps, de ressources et reproductibilité, à condition que `dvc.yaml` déclare bien toutes les dépendances et tous les paramètres.

### Question 5 — DVC et MLflow : recouvrement ou complémentarité ?

| Critère | DVC | MLflow |
| --- | --- | --- |
| Objectif | Versionner les données, reproduire les pipelines | Suivre les expériences, gérer les modèles |
| Pipeline | Dépendances et reproduction des étapes | Suivi des exécutions |
| Modèles | Suivi des fichiers de modèles | Model Registry, versions, alias |
| Stockage | Cache local et stockage distant DVC | Backend de suivi et artefacts |

Les deux se recoupent un peu, mais leurs rôles diffèrent. On utilise Git + DVC + MLflow ensemble pour répondre à : quel code, quelles données, quels paramètres, quels résultats, quel modèle déployé.

## Conclusion

DVC permet de gérer les gros fichiers, de restaurer des versions de datasets et de rejouer les pipelines. Associé à Git et MLflow, il facilite la collaboration, la reproductibilité et la traçabilité.
