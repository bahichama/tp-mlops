# TP09 — Conteneurisation Docker et déploiement Kubernetes

## 1. Présentation

Conteneurisation et déploiement d'un modèle de détection de fraude bancaire, réutilisant le modèle des TP précédents. Une API FastAPI est déployée avec Docker, puis son exécution et sa disponibilité sont gérées par Kubernetes.

## 2. Objectifs

- Comprendre images et conteneurs Docker.
- Conteneuriser une API de prédiction FastAPI.
- Optimiser la construction avec le cache Docker.
- Exporter et importer une image.
- Créer un cluster Kubernetes local avec kind.
- Déployer avec Deployment et Service.
- Tester la répartition des requêtes entre pods.
- Démontrer scaling et auto-réparation.
- Réaliser un Rolling Update sans interruption.
- Simuler une panne et faire un rollback.

## 3. Technologies

| Technologie | Rôle |
|---|---|
| Python 3.12 | Environnement du conteneur |
| FastAPI | API REST de prédiction |
| scikit-learn 1.9.1 | Modèle de Machine Learning |
| Docker Desktop | Conteneurisation |
| Kubernetes | Orchestration |
| kind 0.33.0 | Cluster Kubernetes local |
| kubectl 1.36.1 | Administration Kubernetes |
| VS Code, Git | Développement, versionnement |

## 4. Structure du projet

```text
fraude-api/
|-- api/            main.py, client.py
|-- models/         model.pkl
|-- k8s/            deployment.yaml, service.yaml
|-- requirements.txt
|-- Dockerfile
|-- .dockerignore
|-- README.md
```

## 5. Architecture

```text
Client HTTP -> Kubernetes Service -> Deployment
                                     |-- Pod 1 : FastAPI + modèle
                                     |-- Pod 2 : FastAPI + modèle
```

Le Service donne une adresse unique et répartit les requêtes entre les pods disponibles.

## 6. API de prédiction

- `GET /health` : vérifie la disponibilité.
- `POST /predict` : reçoit `montant`, `anciennete`, `freq_24h`, `nuit`.

```json
{ "montant": 1800, "anciennete": 30, "freq_24h": 4, "nuit": 1 }
```

Résultat avec notre modèle :

```json
{ "fraude": true, "probabilite": 0.6738, "version": "1.0" }
```

La réponse complète contient aussi `hote`. L'énoncé attend 0.8899 ; notre modèle donne 0.6738, valeur confirmée en local, dans Docker et dans Kubernetes.

## 7. Partie A — Docker

```powershell
docker build -t fraude-api:1.0 .
docker run -d --name fraude -p 8000:8000 fraude-api:1.0
docker ps
Invoke-RestMethod http://localhost:8000/health
```

Documentation interactive : http://localhost:8000/docs

```powershell
docker logs fraude
docker stats --no-stream fraude
docker stop fraude
docker rm fraude
```

## 8. Optimisation du cache Docker

| Construction | Durée |
|---|---:|
| Initiale | 84.4 s |
| Reconstruction optimisée | 1.6 s |
| Reconstruction non optimisée | 102.9 s |

Le Dockerfile optimisé installe les dépendances avant de copier le code : les couches des bibliothèques sont réutilisées quand seul le code change. La reconstruction non optimisée est environ 64.3 fois plus lente.

## 9. Portabilité

```powershell
docker save -o fraude-api-1.0.tar fraude-api:1.0
docker load -i fraude-api-1.0.tar
```

Archive : 150.90 Mio. Identifiant avant et après import : `330ad290a183`, ce qui confirme la portabilité.

## 10. Partie B — Kubernetes

```powershell
kind create cluster --name tp-mlops
kubectl get nodes
kind load docker-image fraude-api:1.0 --name tp-mlops
kubectl apply -f k8s/
kubectl get deployments,services,pods
kubectl port-forward service/fraude-api 8080:80
```

Le Deployment maintient deux pods, le Service expose l'application sur le port 80 dans le cluster. L'API est accessible sur http://localhost:8080/docs.

## 11. Répartition des requêtes (2 pods)

```powershell
kubectl run client --rm -i --restart=Never --image=fraude-api:1.0 -- python api/client.py 10
```

Pod 1 : 59 requêtes, pod 2 : 55, total 114, erreurs 0.

## 12. Scaling horizontal

```powershell
kubectl scale deployment fraude-api --replicas=4
```

| Pod | Requêtes |
|---|---:|
| s224d | 18 |
| rs5t4 | 23 |
| 25jlw | 17 |
| tj8gh | 16 |
| Total | 74 |

Quatre pods opérationnels, aucune erreur.

## 13. Auto-réparation

Pod supprimé volontairement : `fraude-api-7b597b698c-rs5t4`. Nouveau pod créé automatiquement : `fraude-api-7b597b698c-cn2kb`, passé à `1/1 Running`. Kubernetes a restauré les quatre replicas ; le Deployment a ensuite été ramené à deux.

## 14. Rolling Update

```powershell
docker build -t fraude-api:2.0 .
kind load docker-image fraude-api:2.0 --name tp-mlops
kubectl set image deployment/fraude-api api=fraude-api:2.0
kubectl rollout status deployment/fraude-api
```

391 requêtes traitées, 0 erreur, coexistence temporaire des versions 1.0 et 2.0, remplacement progressif : aucune interruption observée.

## 15. Panne et rollback

Une version 2.1 volontairement défectueuse charge `models/modele.pkl`, qui n'existe pas :

```text
FileNotFoundError: No such file or directory: 'models/modele.pkl'
```

Pod défectueux en `0/1 Error`, trois redémarrages, mise à jour non terminée, deux pods v2.0 toujours disponibles.

```powershell
kubectl rollout undo deployment/fraude-api
kubectl rollout status deployment/fraude-api
```

Le rollback a restauré la v2.0 avec deux pods fonctionnels.

## 16. Nettoyage

```powershell
kubectl delete -f k8s/
kind delete cluster --name tp-mlops
docker rmi fraude-api:2.0 fraude-api:2.1
Remove-Item fraude-api-1.0.tar
```

L'image `fraude-api:1.0` et les fichiers du projet sont conservés.

## 17. Conclusion

Docker apporte un environnement reproductible et portable. Kubernetes apporte haute disponibilité, répartition des requêtes, scaling, auto-réparation, mise à jour progressive et rollback. La prédiction est identique dans les trois environnements (0.6738) ; elle diffère de la référence 0.8899, donc le modèle de référence reste à vérifier.

## 18. Questions du compte rendu

### Question 1 — Image et conteneur

Une **image** est un ensemble de couches avec le code, les bibliothèques, les dépendances et la configuration. Notre `fraude-api:1.0` contient Python 3.12, FastAPI, scikit-learn, le code de l'API et le modèle. Un **conteneur** est une instance exécutable créée à partir d'une image ; plusieurs conteneurs peuvent partir de la même image.

Après modification de `api/main.py`, l'image existante n'a pas le nouveau code. Il faut reconstruire une image, remplacer le conteneur et le relancer :

```
docker build -t fraude-api:1.1 .
docker stop fraude
docker rm fraude
docker run -d --name fraude -p 8000:8000 fraude-api:1.1
```

### Question 2 — Pourquoi `==` dans `requirements.txt`

`==` fixe la version exacte : `scikit-learn==1.9.1`, celle de l'entraînement. Sans version, pip pourrait installer une version plus récente, avec risques : modèle sérialisé incompatible, erreur au chargement de `model.pkl`, comportement différent, prédictions différentes, environnement non reproductible. Pour aller plus loin, on fige aussi les dépendances indirectes et l'image de base.

### Question 3 — Durées de reconstruction et cache

| Construction | Durée |
| --- | ---: |
| Initiale | 84.4 s |
| Optimisée | 1.6 s |
| Non optimisée | 102.9 s |

102.9 / 1.6 ≈ 64.3 : la version non optimisée est environ 64.3 fois plus lente.

Docker construit l'image en couches et réutilise celles dont l'instruction et les dépendances n'ont pas changé. Dockerfile optimisé :

```
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY api/ ./api/
```

Quand seul le code change, les couches des bibliothèques restent valides. Dockerfile non optimisé :

```
COPY . .
RUN pip install --no-cache-dir -r requirements.txt
```

Chaque modification du code invalide la copie et les couches suivantes : tout est réinstallé. L'ordre des instructions compte beaucoup.

### Question 4 — `RUN`, `CMD`, `--host 0.0.0.0`, `EXPOSE`

`RUN` s'exécute **à la construction** de l'image (ex. installer les dépendances). `CMD` définit la commande lancée **au démarrage** du conteneur :

```
CMD ["uvicorn", "api.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

`0.0.0.0` fait écouter le serveur sur toutes les interfaces du conteneur ; avec `127.0.0.1`, il ne serait joignable que de l'intérieur. `EXPOSE 8000` ne fait que documenter le port, il ne le publie pas. Pour y accéder depuis Windows il faut `-p 8000:8000` (alors http://localhost:8000).

### Question 5 — Deployment, Service, étiquette

Le **Deployment** maintient l'état désiré (ici 2 replicas) : création des pods, maintien du nombre, remplacement des pods défaillants, mises à jour progressives, retour arrière. Le **Service** donne une adresse stable et répartit les requêtes. L'étiquette `app: fraude-api` identifie nos pods, et le Service les sélectionne avec :

```
selector:
  app: fraude-api
```

Avec `app: fraude`, le selector ne correspondrait à aucun pod : le Service n'aurait aucune destination, les pods tourneraient mais l'API serait injoignable. Labels et selectors doivent être cohérents.

### Question 6 — `0/1` puis `1/1`, et rôle de la readinessProbe

`0/1` : le conteneur n'est pas encore prêt (Python, imports, chargement du modèle, démarrage d'Uvicorn). La `readinessProbe` interroge `/health` ; une fois la réponse correcte, le pod passe à `1/1` et reçoit du trafic.

Pour la v2.1, avec `modele.pkl` introuvable, nous avons observé : pod en `0/1 Error`, trois redémarrages, déploiement non terminé, deux pods v2.0 toujours disponibles. Sans readinessProbe, Kubernetes pourrait considérer un conteneur comme disponible avant que l'application soit réellement prête, ce qui provoquerait des échecs de requêtes. Ici, le conteneur plantait au démarrage, donc Kubernetes détectait la panne même sans la probe. Nous avons ensuite fait `kubectl rollout undo deployment/fraude-api` : la v2.0 est revenue avec deux pods fonctionnels.

### Question 7 — Erreurs pendant la mise à jour et `preStop`

| Indicateur | Résultat |
| --- | ---: |
| Requêtes traitées | 391 |
| Erreurs | 0 |
| Taux d'erreur | 0 % |

Les deux versions ont coexisté pendant le remplacement progressif, sans interruption observée. La ligne `preStop` :

```
lifecycle:
  preStop:
    exec:
      command: ["sleep", "5"]
```

Elle laisse cinq secondes avant l'arrêt effectif, le temps que le pod soit retiré des destinations du Service et que les requêtes en cours se terminent, ce qui réduit le risque d'interruption. Elle ne suffit pas seule : il faut aussi une bonne stratégie d'arrêt, un délai de terminaison suffisant et la readinessProbe.

### Question 8 — Avantage et mesure obtenue

| Avantage | Mesure obtenue |
| --- | --- |
| Cohérence | Score de 0.6738 en local, Docker et Kubernetes |
| Portabilité | Archive TAR de 150.90 Mio importée ; identifiant conservé `330ad290a183` |
| Optimisation | Reconstruction en 1.6 s contre 102.9 s |
| Répartition | 114 requêtes sur deux pods (59 et 55), 0 erreur |
| Évolutivité | 2 à 4 replicas ; 18, 23, 17 et 16 requêtes, 74 au total, 0 erreur |
| Auto-réparation | `rs5t4` supprimé, `cn2kb` créé, retour à 4 replicas `1/1 Running` |
| Haute disponibilité | Rolling Update : 391 requêtes, 0 erreur |
| Tolérance aux pannes | v2.1 défectueuse détectée, 2 pods v2.0 maintenus |
| Rollback | Retour à la v2.0 avec 2 pods fonctionnels |

Les totaux avec 2 et 4 pods viennent de tests de durées différentes : ils montrent la répartition, pas un gain de débit proportionnel. L'énoncé donne 0.8899 comme référence alors que notre modèle donne 0.6738 dans les trois environnements : le test de cohérence est réussi pour notre modèle, mais l'origine de l'écart demande de vérifier les versions des modèles.

## 19. Conclusion du compte rendu

Docker garantit un environnement portable et accélère les builds grâce au cache. Kubernetes maintient les replicas, répartit les requêtes, remplace les pods défaillants et permet des mises à jour progressives : 391 requêtes sans erreur pendant le Rolling Update, version fonctionnelle restaurée après une version défectueuse. Cela illustre l'importance de la conteneurisation, de l'orchestration et de la supervision pour déployer des modèles de ML de façon fiable.
