# TP — Containerisation Smart Home

Application d'origine : https://github.com/lachgar/smarthouse.git (commit b9e62ff).
Backend Spring Boot 3.1.5 (Java 17), frontend Angular 14, MySQL et phpMyAdmin.
Les sources métier du dépôt sont conservées. Les fichiers Docker et les paramètres de connexion ont été adaptés pour ce lab.

## 1. Prérequis

- Docker Desktop démarré (Windows) avec Docker Compose v2.
- Vérifier avec `docker version` puis `docker compose version`.
- Arrêter uniquement les services locaux qui occupent 3306, 8085, 8081 ou 80 (MySQL XAMPP, Apache, autres TP). Ne pas supprimer les conteneurs ou volumes d'autres projets.

## 2. Structure

- Smart_Home_back/ : backend, pom.xml, sources et Dockerfile multi-stage.
- smartHome-front/ : Angular, sources, package-lock.json, Dockerfile et nginx.conf.
- docker-compose.yml : les quatre services.
- .env.example : paramètres de développement (facultatif).

## 3. Construire et démarrer

Depuis le dossier SmartHome-Docker (celui avec docker-compose.yml) :

    docker compose config
    docker compose build
    docker compose up -d
    docker compose ps
    docker compose logs -f backend

Les mots de passe définis par défaut sont adaptés uniquement à un TP local. On peut copier .env.example vers .env et les modifier **avant** le premier démarrage. Une base déjà initialisée conserve ses propres identifiants ; changer .env ne modifie pas automatiquement le mot de passe MySQL existant.

## 4. Accéder et tester

| Service | Adresse |
|---|---|
| Frontend Angular | http://localhost |
| Backend Spring Boot (catégories) | http://localhost:8085/api/controller/categorie/ |
| Backend Spring Boot (appareils) | http://localhost:8085/api/controller/appareil/ |
| phpMyAdmin | http://localhost:8081 |
| MySQL | localhost:3306 |

Connecter phpMyAdmin avec l'utilisateur **smarthome**, mot de passe **smarthome** (ou MYSQL_PASSWORD dans .env). Base : **smart-house**.
Le compte applicatif non-root reçoit les droits sur cette base. Hibernate crée les tables au démarrage. Les premiers GET peuvent renvoyer une liste vide [] : ajouter des catégories/appareils via Angular puis vérifier dans phpMyAdmin.

Tester également les endpoints via Nginx :
    curl.exe http://localhost/api/controller/categorie/
    curl.exe http://localhost/api/controller/appareil/

L'API Angular de production utilise /api/controller/ et Nginx redirige les requêtes vers backend:8085 sur le réseau Docker.
En mode de développement Angular (ng serve), l'URL d'origine http://localhost:8085 est conservée.

## 5. Captures à réaliser pour le rapport

1. Structure du projet.
2. Dockerfiles backend et frontend.
3. docker compose build (construction réussie).
4. docker compose ps (4 services).
5. Dashboard frontend (liste des appareils et catégories).
6. phpMyAdmin : base smart-house et tables après démarrage du backend.
7. Appels REST en HTTP 200.
8. docker compose logs backend (démarrage Spring Boot).

## 6. Arrêt

    docker compose down

Les données restent dans le volume mysql_data. Ne lancer `docker compose down -v` que si les données de ce TP peuvent être définitivement effacées.

## Corrections par rapport à l'énoncé

- Le JAR Maven est copié avec COPY --from=builder, au lieu d'exiger une compilation préalable sur l'hôte.
- La vérification de santé se trouve dans le service MySQL et le backend attend service_healthy.
- MySQL est fixé à la série 8.0 ; l'application se connecte au nom Docker mysql et utilise un compte dédié.
- Les ports sont exposés sur loopback (127.0.0.1) pour le TP local.
- Nginx sert Angular et transmet les appels REST ; PrimeFlex est chargé depuis la dépendance locale.
- Angular 14 utilise un environnement historique Node 14/npm 6 pour rester compatible avec le lockfile v1. Ce stack ancien n'est pas recommandé en production.
- La compilation Docker ignore les tests Maven existants qui exigent MySQL avant le lancement des conteneurs.
- Le ZIP contient le code source d'origine et les fichiers adaptés. Une exécution complète Docker reste nécessaire pour valider le démarrage sur la machine du TP.
