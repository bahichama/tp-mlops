# TP10 — Déploiement et sécurité d'une API REST

## 1. Objectif

Construire, tester, déployer et sécuriser une API REST de détection de fraude utilisant un modèle de Machine Learning. Technologies : Python, FastAPI, Flask, Pydantic, scikit-learn, Uvicorn, HTTPS, Docker.

## 2. Mesures de performance (étapes 6 et 7)

| Mesure | Débit (req/s) | Médiane (ms) | p95 (ms) |
|--------|---------------|--------------|----------|
| Modèle chargé une seule fois | non relevé | 2065.9 | 2093.8 |
| Modèle rechargé à chaque appel | non relevé | 2103.3 | 2130.0 |
| 1 processus, 20 clients | 9 | 2096.4 | 2407.1 |
| 2 processus, 20 clients | 9 | 2081.4 | 2492.7 |

Tests de charge : 200 requêtes. Tests de concurrence : 400 requêtes, 20 clients simultanés.

- Le modèle chargé une fois a la médiane la plus faible.
- Avec 20 clients, les deux configurations atteignent environ 9 req/s.
- Un deuxième processus n'a pas amélioré le débit mesuré.
- Les temps dépendent de l'environnement local et de la charge.

## 3. Sécurité (étapes 9 à 16)

| Pratique | Attaque / vérification | Brouillon | Version sécurisée |
|----------|------------------------|-----------|-------------------|
| 1. HTTPS | Espion réseau | HTTP non chiffré, interception possible | HTTPS, données chiffrées |
| 2. Clé API | Dictionnaire de 14 clés | Clé admin trouvée, HTTP 200 | 14 tentatives refusées, HTTP 401 |
| 3. Secrets | `docker history`, `printenv` | Clé intégrée à l'image | Aucun secret dans l'image |
| 4. Validation | Six entrées piégées | 3 HTTP 200 et 3 HTTP 500 | 6 HTTP 422 |
| 5. Limite de débit | 100 requêtes | 100 HTTP 200 | 60 HTTP 200 et 40 HTTP 429 |
| 6. Erreurs discrètes | `montant = abc` | Trace de 4888 caractères | HTTP 422, 151 caractères |
| 7. Sans privilèges | `whoami`, `touch` dans models | root, création autorisée | app, Permission denied |
| 8. Journal | Lecture des logs | Clé et données client visibles | Identifiant, version, probabilité, durée |

## 4. Correction des erreurs du brouillon

`debug=True` est passé à `debug=False`. Avant : HTTP 500, 4888 caractères (chemins internes, bibliothèques, instruction fautive visibles). Après : HTTP 500, 21 caractères, `Internal Server Error`. La trace reste dans les journaux du serveur mais n'est plus renvoyée au client.

## 5. Résultats Docker

- Image vulnérable `fraude-api:mauvais` : utilisateur root (UID 0), écriture dans `models/` autorisée.
- Image sécurisée `fraude-api:securisee` : utilisateur `app` (UID 1000), écriture dans `models/` refusée.

Prédiction depuis le conteneur sécurisé : HTTP 200, `fraude: true`, `probabilite: 0.8899`, `version_modele: 1.0.0`.

## 6. Conclusion générale

La sécurisation d'une API de ML demande plusieurs protections complémentaires : HTTPS, clé API forte fournie au déploiement, validation stricte avec Pydantic, limitation de débit, erreurs sans code interne, conteneur sans privilèges root, journaux utiles sans secrets.

Limite connue : le compteur de requêtes est en mémoire et non partagé entre processus ; en production, une passerelle ou Redis serait préférable. L'API brouillon garde une clé codée en dur et journalise des données sensibles : c'est une démonstration volontairement vulnérable, à exécuter uniquement dans un environnement de test isolé.

## 7. Questions du compte rendu

### Question 1 — `montant=abc` : Flask 500, FastAPI 422

FastAPI aide davantage le développeur client grâce à la validation automatique par Pydantic.

| Framework | Code | Signification |
| --- | ---: | --- |
| Flask | 500 | Erreur interne du serveur |
| FastAPI | 422 | Données incompatibles avec le schéma attendu |

Dans notre Flask, l'entrée invalide provoque une erreur non interceptée. FastAPI détecte que la valeur n'est pas numérique, renvoie 422 avec des informations structurées sur le champ fautif : le développeur sait qu'il doit corriger sa requête. Flask pourrait aussi renvoyer une erreur adaptée, mais seulement avec une validation et une gestion d'exceptions codées à la main.

### Question 2 — 404, 405 et 422

| Code | Signification | Exemple |
| --- | --- | --- |
| 404 | Not Found | Route inexistante |
| 405 | Method Not Allowed | GET sur une route définie en POST |
| 422 | Unprocessable Content | Données non conformes au schéma |

404 : la ressource n'existe pas. 405 : la route existe mais la méthode n'est pas acceptée. 422 : les données ne respectent pas les règles de validation (par ex. `montant=abc` ou champ obligatoire absent).

### Question 3 — Médianes de l'étape 6 et tests de l'étape 5

| Configuration | Médiane | p95 |
| --- | ---: | ---: |
| Modèle chargé une fois | 2065.9 ms | 2093.8 ms |
| Modèle rechargé à chaque appel | 2103.3 ms | 2130.0 ms |

Rapport : 2103.3 / 2065.9 = 1.0181. Différence : 37.4 ms, soit environ +1.81 %. Dégradation mesurable mais faible par rapport à la latence totale dans notre environnement.

Les cinq tests de l'étape 5 vérifient le fonctionnement (disponibilité, validité des réponses, traitement, erreurs) : `main_lent.py` donne des réponses correctes mais lentes, et ils ne fixent aucun seuil de latence. Il faudrait des tests de performance ou de charge (médiane, p95/p99, débit, mémoire, comportement concurrent). Bonne pratique : charger le modèle une seule fois au démarrage.

### Question 4 — Débits de l'étape 7 et `--workers 2`

| Configuration | Débit | Médiane | p95 |
| --- | ---: | ---: | ---: |
| 1 processus | 9 req/s | 2096.4 ms | 2407.1 ms |
| 2 processus | 9 req/s | 2081.4 ms | 2492.7 ms |

Deux processus n'ont pas amélioré le débit (ressources matérielles, concurrence entre processus, coût de prédiction). Le nombre de workers doit s'adapter à la machine.

Avec deux workers, la limite de 60 requêtes par minute n'est **plus respectée exactement** : le compteur est en mémoire du processus, donc chaque worker a le sien. Une même clé pourrait cumuler jusqu'à 120 requêtes acceptées par minute. Pour une limite globale : stockage partagé (Redis), limitation centralisée ou passerelle API/reverse proxy, appliqués de façon cohérente à tous les workers et replicas.

### Question 5 — Clé de 43 caractères aléatoires en HTTP

Non, elle ne serait pas protégée : la longueur et l'aléa résistent aux tentatives de devinette, mais HTTP ne chiffre rien, et notre test d'interception montre que la clé circule en clair. HTTPS (TLS) protège contre la lecture et la modification en transit et authentifie le serveur si le certificat est vérifié. Il faut donc toujours combiner : clé longue et aléatoire, HTTPS avec validation du certificat, gestion sécurisée des secrets, rotation et révocation des clés, et limitation des tentatives. L'authentification ne remplace pas le chiffrement, ni l'inverse.

### Question 6 — Essais de clés non comptés par `limiter_debit`

Nos 14 clés incorrectes ont reçu 401, mais la limitation de débit intervient après la vérification de la clé : ces échecs ne sont pas comptés, donc un attaquant peut tenter énormément de clés. Protections possibles : limiter les tentatives d'authentification (par IP ou identité), compter aussi les réponses 401, ajouter un délai progressif après échecs répétés, limiter globalement le trafic entrant, détecter les comportements anormaux, alerter, utiliser des clés fortes avec rotation. Une limitation centralisée (Redis, passerelle API) partage les compteurs entre workers. Il faut éviter un blocage trop agressif qui gênerait les utilisateurs légitimes.

### Question 7 — `.env` dans `.gitignore` et `.dockerignore`

| Fichier | Rôle |
| --- | --- |
| `.gitignore` | Empêcher l'ajout de `.env` au dépôt Git |
| `.dockerignore` | Exclure `.env` du contexte de construction Docker |

Sans `.gitignore`, `.env` pourrait entrer dans l'historique et être publié. Sans `.dockerignore`, il serait envoyé au moteur de build et pourrait être copié dans une couche de l'image, où il reste même s'il est supprimé ensuite. En production, la clé est fournie au déploiement (gestionnaire de secrets, Docker Secrets, secrets Kubernetes bien protégés, variables protégées de la plateforme, fichier secret monté avec droits restreints), jamais dans le code, l'image ou les journaux. `.gitignore` ne retire pas un secret déjà dans l'historique : en cas d'exposition, il faut révoquer ou remplacer la clé.

### Question 8 — `nuit = 7` : pourquoi c'est plus dangereux qu'une erreur 500

`nuit` est binaire (0 jour, 1 nuit) : 7 est invalide, mais le modèle peut l'accepter et calculer une probabilité sans erreur technique. Une application cliente prendra alors cette prédiction pour valide alors qu'elle repose sur une donnée incohérente, qui peut passer inaperçue dans une décision métier. Une erreur 500, au moins, est visible.

| Version | Résultats des six entrées piégées |
| --- | --- |
| Brouillon | 3 HTTP 200 et 3 HTTP 500 |
| Sécurisée | 6 HTTP 422 |

Pydantic contrôle types et contraintes métier : montant valide, ancienneté valide, fréquence cohérente, `nuit` valant 0 ou 1. La validation syntaxique des types ne suffit pas, il faut aussi une validation sémantique.

### Question 9 — Code de l'API ou déploiement ?

| Pratique | Couche principale | Moyens |
| --- | --- | --- |
| HTTPS | Serveur et réseau | TLS et certificat |
| Clé API | Code de l'API | Vérification de `X-API-Key` |
| Secrets | Code et déploiement | Variables d'environnement, exclusions Git/Docker |
| Validation des entrées | Code de l'API | Pydantic et contraintes métier |
| Limitation du débit | Code ou infrastructure | Rate limiting, Redis, passerelle |
| Erreurs discrètes | Code et serveur | Gestion des exceptions, debug désactivé |
| Sans privilèges | Conteneur | Utilisateur non-root dans le Dockerfile |
| Journalisation | Code et infrastructure | Journaux structurés, données sensibles protégées |

Observé : message d'erreur passé de 4888 à 21 caractères (`Internal Server Error`) après désactivation du debug ; conteneur vulnérable en root avec écriture dans `models`, conteneur sécurisé en `app` (UID 1000) avec écriture refusée (moindre privilège). Les journaux doivent aussi être protégés, car identifiants et probabilités sont sensibles. La sécurité repose sur plusieurs couches : aucune protection seule ne suffit.

## 8. Conclusion du compte rendu

Ce TP a permis de développer, tester, optimiser, conteneuriser et sécuriser une API REST de détection de fraude. Flask et FastAPI ont été comparés, les temps de réponse et le comportement de plusieurs processus mesurés, et les risques liés à HTTP, aux clés faibles, aux entrées invalides, aux erreurs détaillées et aux conteneurs root étudiés. La version sécurisée produit une prédiction valide (HTTP 200, fraude true, probabilité 0.8899, version 1.0.0). Restent à améliorer avant la production : compteurs de débit partagés, limitation des tentatives d'authentification et gestion centralisée des secrets.
