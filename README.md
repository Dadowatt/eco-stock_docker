Eco Stock Docker
Présentation

Eco Stock Docker est une application de gestion d'inventaire conteneurisée avec Docker.

Le projet regroupe une application frontend développée avec Angular et une API backend développée avec Django REST Framework.

L'objectif de cette version Docker est de fournir un environnement de développement et d'exécution simple, reproductible et isolé, permettant de lancer l'ensemble de l'application avec une seule commande Docker Compose.

Architecture du projet

L'application est composée de deux services principaux :

Frontend : application web Angular servie par Nginx
Backend : API REST développée avec Django REST Framework

Les deux services communiquent à travers le réseau Docker créé par Docker Compose.

                    Eco Stock Application
                           |
             +-------------+-------------+
             |                           |
             v                           v
      +-------------+             +-------------+
      |  Frontend   |             |   Backend   |
      |   Angular   |  HTTP/API   |    Django   |
      |    Nginx    | ----------> |     REST    |
      +-------------+             +-------------+
             |                           |
             |                           |
        Port 4200                   Port 8000
             |                           |
             v                           v
       localhost:4200             localhost:8000

Technologies utilisées
Frontend
Angular
TypeScript
HTML5
CSS3
Nginx
Node.js
Backend
Python
Django
Django REST Framework
SQLite
Conteneurisation
Docker
Docker Compose
Nginx
Docker Network
Structure du dépôt
eco-stock-docker/
│
├── .gitignore
├── docker-compose.yml
├── README.md
│
├── eco-stock-front/
│   ├── Dockerfile
│   ├── nginx.conf
│   ├── package.json
│   ├── package-lock.json
│   ├── angular.json
│   ├── public/
│   └── src/
│       └── app/
│
└── eco-stock_backend-Moussa/
    ├── Dockerfile
    ├── manage.py
    ├── requirements.txt
    ├── config/
    └── inventaire/

Prérequis

Avant de lancer le projet, les logiciels suivants doivent être installés :

Docker Desktop
Git

Docker Desktop doit être démarré avant l'exécution des commandes Docker.

Pour vérifier l'installation :

docker --version


Puis :

docker compose version


Pour vérifier Git :

git --version

Installation

Cloner le dépôt :

git clone https://github.com/Dadowatt/eco-stock_docker.git


Accéder au projet :

cd eco-stock-docker

Lancement avec Docker Compose

Construire les images et démarrer les conteneurs :

docker compose up --build -d


Cette commande :

construit l'image du backend ;
construit l'image du frontend ;
crée le réseau Docker ;
démarre le backend ;
démarre le frontend.

Vérifier l'état des conteneurs :

docker compose ps


Un résultat similaire est attendu :

NAME                SERVICE    STATUS
eco-stock-backend   backend    Up
eco-stock-front     frontend   Up

Accès à l'application

Une fois les conteneurs démarrés, le frontend est accessible à l'adresse :

http://localhost:4200


L'API backend est accessible à :

http://localhost:8000


L'interface Django REST Framework peut notamment être consultée via :

http://localhost:8000/api/warehouses/

Configuration Docker Compose

Le fichier docker-compose.yml définit les deux services de l'application :

services:

  backend:
    build:
      context: ./eco-stock_backend-Moussa
    container_name: eco-stock-backend
    ports:
      - "8000:8000"

  frontend:
    build:
      context: ./eco-stock-front
    container_name: eco-stock-front
    ports:
      - "4200:80"
    depends_on:
      - backend


Le backend est exposé sur le port 8000 de la machine hôte.

Le frontend est exposé sur le port 4200 et utilise le port 80 à l'intérieur du conteneur Nginx.

Réseau Docker

Les services communiquent sur le réseau Docker créé automatiquement par Docker Compose.

Le frontend peut communiquer avec le backend en utilisant le nom du service Docker :

backend


Il ne faut pas utiliser localhost pour désigner le backend depuis le conteneur frontend.

Depuis un conteneur Docker :

localhost


désigne le conteneur lui-même.

Le nom du service permet donc d'accéder au backend à travers le réseau Docker :

http://backend:8000


Depuis le navigateur de l'utilisateur, l'application utilise cependant l'adresse exposée sur la machine hôte :

http://localhost:8000

Gestion des conteneurs
Démarrer l'application
docker compose up -d

Construire et démarrer
docker compose up --build -d

Arrêter les conteneurs
docker compose stop

Redémarrer les conteneurs
docker compose restart

Arrêter et supprimer les conteneurs
docker compose down

Afficher l'état des services
docker compose ps

Afficher les logs
docker compose logs

Suivre les logs en temps réel
docker compose logs -f

Afficher uniquement les logs du backend
docker compose logs backend

Afficher uniquement les logs du frontend
docker compose logs frontend

Reconstruction des images

Après une modification du Dockerfile, des dépendances ou de la configuration de build, reconstruire les images avec :

docker compose build --no-cache


Puis démarrer les services :

docker compose up -d


Pour reconstruire et démarrer directement :

docker compose up --build -d

Backend

Le backend est développé avec Django REST Framework.

Il contient notamment :

eco-stock_backend-Moussa/
│
├── manage.py
├── requirements.txt
│
├── config/
│   ├── settings.py
│   ├── urls.py
│   ├── asgi.py
│   └── wsgi.py
│
└── inventaire/
    ├── models.py
    ├── serializers.py
    ├── views.py
    ├── urls.py
    ├── admin.py
    └── migrations/

API

L'API expose les fonctionnalités liées à la gestion des stocks et des entrepôts.

Exemple d'accès à l'API :

http://localhost:8000/api/warehouses/


Une réponse HTTP 200 indique que l'endpoint est correctement accessible.

Exemple de vérification depuis PowerShell :

Invoke-WebRequest http://localhost:8000/api/warehouses/

Frontend

Le frontend est développé avec Angular.

Il contient notamment les fonctionnalités suivantes :

authentification ;
tableau de bord ;
gestion des produits ;
création de produits ;
modification de produits ;
consultation des détails d'un produit ;
déplacement de produits ;
gestion des entrepôts ;
création d'entrepôts ;
modification d'entrepôts ;
consultation des détails d'un entrepôt.

La structure principale est organisée autour des modules fonctionnels :

src/app/
│
├── core/
│   ├── config/
│   ├── guards/
│   ├── interceptors/
│   ├── models/
│   └── services/
│
├── features/
│   ├── auth/
│   ├── dashboard/
│   ├── products/
│   └── warehouses/
│
└── layout/
    └── main-layout/

Build du frontend

Le frontend est construit à l'intérieur du conteneur Node.js.

Le processus Docker effectue notamment :

npm ci


puis :

npm run build


Les fichiers Angular générés sont ensuite copiés dans Nginx afin d'être servis comme application web statique.

Le processus suit donc une architecture multi-stage :

Node.js
   |
   | npm ci
   |
   | npm run build
   v
Angular build
   |
   v
Nginx
   |
   v
Application web

Nginx

Le frontend de production est servi par Nginx.

Le conteneur frontend utilise :

nginx:alpine


Le port interne utilisé par Nginx est :

80


Il est exposé sur le port 4200 de la machine :

4200:80


L'application est donc disponible sur :

http://localhost:4200

Tests

Les projets frontend et backend disposent de tests.

Pour le frontend Angular, les tests peuvent être exécutés depuis le dossier :

cd eco-stock-front


Puis :

npm test


Pour le backend Django :

cd eco-stock_backend-Moussa


Puis :

python manage.py test


Dans l'environnement Docker, les tests peuvent également être exécutés directement dans les conteneurs.

Backend :

docker compose exec backend python manage.py test


Frontend :

docker compose exec frontend


Le conteneur frontend étant basé sur Nginx en production, les tests Angular sont généralement exécutés avant la construction de l'image ou directement depuis l'environnement Node.js de développement.

Vérification du fonctionnement

Après le démarrage :

docker compose up --build -d


vérifier les conteneurs :

docker compose ps


Puis vérifier les logs :

docker compose logs


Le backend doit notamment afficher un serveur Django actif.

Exemple :

Watching for file changes with StatReloader


Le frontend doit afficher un démarrage Nginx sans erreur critique.

Exemple :

Configuration complete; ready for start up


Une requête vers l'API doit également retourner un code HTTP 200.

Exemple :

GET /api/warehouses/ HTTP/1.1" 200

Développement local sans Docker

Le projet peut également être utilisé séparément pour le développement.

Backend

Accéder au dossier backend :

cd eco-stock_backend-Moussa


Créer et activer un environnement virtuel :

python -m venv .venv


Sous Windows PowerShell :

.\.venv\Scripts\Activate.ps1


Installer les dépendances :

pip install -r requirements.txt


Lancer Django :

python manage.py runserver


Le backend sera disponible sur :

http://localhost:8000

Frontend

Accéder au dossier frontend :

cd eco-stock-front


Installer les dépendances :

npm ci


Lancer Angular en développement :

npm start


ou, selon la configuration du projet :

ng serve


Le frontend sera généralement disponible sur :

http://localhost:4200

Git

Le dépôt principal de cette version Docker est :

https://github.com/Dadowatt/eco-stock_docker.git


Le dépôt regroupe le frontend, le backend et la configuration Docker afin de fournir une version centralisée de l'application.

Les anciens dépôts frontend et backend restent indépendants de ce dépôt Docker.

Bonnes pratiques

Avant de pousser des modifications :

git status


Ajouter les modifications :

git add .


Créer un commit :

git commit -m "Description de la modification"


Envoyer les modifications :

git push


Pour récupérer les dernières modifications :

git pull

Arrêt complet de l'environnement

Pour arrêter et supprimer les conteneurs ainsi que le réseau Docker associé :

docker compose down


Pour reconstruire ensuite l'ensemble du projet :

docker compose up --build -d

Dépannage
Les conteneurs ne démarrent pas

Vérifier leur état :

docker compose ps


Puis consulter les logs :

docker compose logs

Le backend ne répond pas

Consulter uniquement ses logs :

docker compose logs backend


Vérifier également que le port 8000 n'est pas déjà utilisé par une autre application.

Le frontend ne répond pas

Consulter les logs Nginx :

docker compose logs frontend


Vérifier que le port 4200 n'est pas déjà utilisé.

Les modifications ne sont pas prises en compte

Reconstruire les images :

docker compose down
docker compose up --build -d


Si nécessaire, effectuer une reconstruction sans cache :

docker compose build --no-cache
docker compose up -d

Vérifier les images Docker
docker images

Vérifier les réseaux Docker
docker network ls

Sécurité

Les informations sensibles ne doivent pas être stockées directement dans le dépôt Git.

Il est recommandé d'utiliser des variables d'environnement pour les paramètres sensibles tels que :

SECRET_KEY
DATABASE_URL
API_KEYS
PASSWORDS
TOKENS


Les fichiers contenant des secrets doivent être ajoutés au .gitignore.

Avant chaque publication :

git status


et vérifier qu'aucune information sensible n'est présente dans les fichiers à publier.

État du projet

Le projet est actuellement configuré pour fonctionner avec :

Frontend Angular
        |
        v
Nginx
        |
        v
Docker Network
        |
        v
Django REST API
        |
        v
SQLite


Les conteneurs frontend et backend sont construits et démarrés avec Docker Compose.

La vérification de l'environnement Docker doit notamment confirmer :

eco-stock-backend   Up
eco-stock-front     Up

Licence

Ce projet est un projet logiciel développé dans le cadre du développement de l'application Eco Stock.

Les conditions de réutilisation et de distribution peuvent être définies ultérieurement selon les besoins du projet.

Développeuse

**Dado Watt**