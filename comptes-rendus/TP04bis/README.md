# TP04 bis — Prendre en main Git et ses équivalents DVC

## Questions du compte rendu

### Question 1 — Les quatre zones de Git

Répertoire de travail, zone d'indexation (staging), dépôt local, dépôt distant.

| Commande | De | Vers |
| --- | --- | --- |
| `git add` | Répertoire de travail | Zone d'indexation |
| `git commit` | Zone d'indexation | Dépôt local |
| `git push` | Dépôt local | Dépôt distant |
| `git pull` | Dépôt distant | Dépôt local et répertoire de travail |

### Question 2 — `data/` absent de `git status` ; deux raisons de ne pas commiter le CSV

Une fois `data/` listé dans `.gitignore`, Git ignore ses fichiers non suivis : ils restent sur le disque mais n'apparaissent plus. (`.gitignore` ne retire pas un fichier déjà suivi.)

Deux raisons de ne pas commiter `data/transactions.csv` : chaque version d'un gros fichier alourdit l'historique, et des données qui changent souvent rendent le clonage et le partage inefficaces. DVC suit les versions sans stocker le contenu dans Git.

### Question 3 — `git diff` vide après `git add`

Le changement n'est pas perdu : il est dans l'index. `git diff` compare le répertoire de travail à l'index, donc il n'y a plus de différence. Pour voir ce qui est préparé pour le prochain commit :

```
git diff --cached
```

(équivalent : `git diff --staged`).

### Question 4 — `git restore` et `git revert`

`git restore` remet un fichier dans son état (répertoire de travail ou index) et peut **faire perdre des modifications non enregistrées**. `git revert` crée un **nouveau commit** qui annule un commit précédent, sans toucher à l'historique.

Sur un commit déjà poussé, on utilise `git revert` : on ne réécrit pas l'historique partagé et les collègues récupèrent normalement le commit d'annulation.

### Question 5 — `HEAD detached at v1`

HEAD pointe directement sur le commit du tag `v1` au lieu d'une branche : on consulte une ancienne version sans toucher à la branche principale. Pour en sortir :

```
git switch main
```

Pour y travailler sans perdre ses commits, créer une branche :

```
git switch -c essai-v1
```

Sans branche, les nouveaux commits risquent de devenir inaccessibles en quittant l'état détaché.

### Question 6 — Fast-forward (étape 7) et commit de fusion (étape 8)

À l'étape 7, `main` n'a pas avancé pendant le travail sur `essai-profondeur-14` : `main` est un ancêtre direct. Git déplace simplement le pointeur, c'est un fast-forward, sans commit de fusion.

```
A --- B --- C (essai-profondeur-14)       après :   A --- B --- C (main)
      ^
     main
```

À l'étape 8, `main` et `essai-a` ont évolué séparément depuis un ancêtre commun et modifient la même ligne de `train.py` (profondeur 12 d'un côté, 8 de l'autre). Il y a un conflit à résoudre, puis Git crée un commit de fusion à deux parents.

```
A --- B --- C --- M (main)
       \         /
        D ------ (essai-a)
```

`git log --graph` montre une divergence puis une convergence. Ces schémas illustrent la situation et ne reprennent pas les identifiants de nos commits.

### Question 7 — `! [rejected] ... (fetch first)` et `git push --force`

Le dépôt distant contient des commits absents en local ; Git refuse le push pour ne pas écraser le travail des autres. Procédure :

```
git pull --rebase origin main
# en cas de conflit : corriger, puis
git add <fichier>
git rebase --continue
git push origin main
```

(`git pull --no-rebase` avec fusion classique convient aussi.) `git push --force` est dangereux sur une branche partagée : il remplace l'historique distant et peut rendre inaccessibles les commits des autres.

### Question 8 — Pas de `data/` après `git clone`

`data/` est exclu de Git, donc le clone ne l'a pas. Une fois les données sous DVC et les métadonnées publiées :

```
git pull
dvc pull
```

`git pull` apporte les fichiers `.dvc` et la configuration du stockage, `dvc pull` restaure le contenu réel. Sous Windows, l'empreinte se calcule avec :

```
Get-FileHash data/transactions.csv -Algorithm MD5
```

Si elle est identique à celle du fichier `.dvc`, les données récupérées sont bien la version attendue (vérification d'intégrité).

### Question 9 — Qui enregistre la version des données ?

C'est **Git**. `dvc add data/transactions.csv` crée ou met à jour le fichier `.dvc` ; on le commit ensuite :

```
git add data/transactions.csv.dvc
git commit -m "Versionnement des donnees"
```

Le `.dvc` contient l'empreinte et le chemin ; pour un pipeline, `dvc.lock` garde aussi les informations de version. Le contenu réel reste dans le cache DVC (et le stockage distant). `dvc commit` existe, mais il enregistre les contenus dans le cache et met à jour les métadonnées : il ne crée pas de commit Git.

### Question 10 — Correspondance Git / DVC

| Git | DVC | Explication |
| --- | --- | --- |
| `git init` | `dvc init` | Initialiser le suivi DVC |
| `git config` | `dvc config` | Configurer le projet |
| `git status` | `dvc status` | Voir les changements de données et de pipeline |
| `git add` | `dvc add` | Mettre les données sous suivi DVC |
| `git commit` | Délégué à Git | Enregistrer les métadonnées dans l'historique |
| `git log` | Délégué à Git | Consulter l'historique |
| `git diff` | `dvc diff` | Comparer des versions de données |
| `git restore` | `dvc checkout` | Restaurer les données des métadonnées courantes |
| `git switch v1` | `git switch --detach v1` puis `dvc checkout` | Restaurer code et données du tag |
| `git revert` | `git revert` puis `dvc checkout` | Annuler un commit et restaurer les données |
| `git tag` | Délégué à Git | Marquer une version du projet et des données |
| `git switch -c` / `git merge` | `dvc exp run/apply/branch` ; fusion par Git | Gérer les expériences DVC |
| `git remote add` | `dvc remote add` | Déclarer un stockage distant |
| `git push` | `dvc push` | Envoyer les données au stockage distant |
| `git clone` | `git clone` puis `dvc pull` | Récupérer dépôt et données |
| `git fetch` | `dvc fetch` | Télécharger dans le cache local |
| `git pull` | `dvc pull` | Télécharger et restaurer les données |
| `git rm` / `git mv` | `dvc remove` / `dvc move` | Retirer ou déplacer un fichier suivi |

Ces correspondances sont fonctionnelles, pas identiques. Git gère l'historique du code et des métadonnées ; DVC gère le contenu des données et les dépendances des pipelines.

## Conclusion

Ce TP couvre les bases de Git (commits, branches, fusions, conflits, dépôt distant) et leur extension aux données avec DVC. Les deux outils sont complémentaires pour la collaboration, la traçabilité et la reproductibilité.
