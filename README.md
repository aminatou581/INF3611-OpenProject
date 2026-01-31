Projet OpenProject - INF3611

    Nom de l'étudiant : AMINATOU BABA

    Matricule : 23U2787

    URL de l'application : https://23u2787.systeme-res30.app

1. Description de l'application et cas d'usage en entreprise

OpenProject est un logiciel de gestion de projet open source web-based. Il permet la gestion de tâches, la planification de projets (diagrammes de Gantt), le suivi du temps, la gestion des coûts et la documentation via des wikis.

Cas d'usage en entreprise : Il est idéal pour les entreprises (SSII, BTP, Marketing) qui ont besoin de collaborer sur des projets complexes. Il remplace des outils coûteux comme Microsoft Project ou Jira en offrant une souveraineté des données. Il permet aux chefs de projet de suivre l'avancement des équipes en temps réel et de centraliser la communication.
2. Instructions pour démarrer l'application

Pour déployer cette application sur le serveur, suivez ces étapes :

    Clonez le dépôt et placez-vous dans le dossier :
    Bash

    git clone <votre_repo_git>
    cd openproject

    Assurez-vous que le fichier .env est présent avec les variables requises.

    Lancez les conteneurs avec Docker Compose :
    Bash

    docker-compose up -d

    Attendez environ 3 à 5 minutes (le temps que la base de données s'initialise et que Rails démarre), puis accédez à l'URL mentionnée plus haut.

3. Architecture Docker et Services

Le fichier docker-compose.yml orchestre deux services principaux pour faire fonctionner l'application :

    db (PostgreSQL) : C'est le service de base de données. Il stocke toutes les données persistantes d'OpenProject (tâches, utilisateurs, configurations, wikis). Il utilise une image officielle PostgreSQL.

    web (OpenProject) : C'est le cœur de l'application (le serveur web Rails). Il contient la logique métier, l'interface utilisateur et communique avec le service db pour enregistrer les informations. Il écoute sur le port 6090 du serveur (mappé vers le port 80 du conteneur).

4. Variables d'environnement (.env)

Les variables sensibles sont stockées dans un fichier .env pour la sécurité, conformément aux bonnes pratiques.

    POSTGRES_DB, POSTGRES_USER, POSTGRES_PASSWORD : Identifiants pour la connexion sécurisée entre l'application web et la base de données.

    SECRET_KEY_BASE : Clé de chiffrement utilisée par Rails pour sécuriser les sessions utilisateurs et les cookies.

    SMTP_HOST, SMTP_PORT, SMTP_USERNAME, SMTP_PASSWORD : Configuration du serveur mail pour permettre à OpenProject d'envoyer des notifications (assignation de tâches, mises à jour).

5. Sécurité et Certificat TLS

L'application est sécurisée via HTTPS grâce à un certificat Let's Encrypt. La commande utilisée pour générer ce certificat via Certbot et configurer Nginx automatiquement est :
Bash

sudo certbot --nginx -d 23u2787.systeme-res30.app

6. Persistance des données (Bind Volumes)

La persistance est assurée par l'utilisation de bind volumes.

Dans le fichier docker-compose.yml, nous avons configuré des volumes qui lient un dossier du serveur hôte (VPS) à un dossier à l'intérieur du conteneur. Par exemple : ./openproject_app:/var/lib/openproject/pgdata.

Cela garantit que si le conteneur est supprimé ou redémarré, les données (la base de données et les fichiers uploadés) ne sont pas perdues car elles sont physiquement stockées sur le disque dur du VPS et non dans le système de fichiers éphémère du conteneur.
7. Modèle économique (Comment gagner de l'argent)

Voici comment monétiser ce déploiement d'OpenProject:

    SaaS (Software as a Service) : Proposer des abonnements mensuels à des PME locales pour accéder à une instance OpenProject gérée, leur évitant d'avoir à gérer un serveur et la maintenance technique.

    Consulting et Formation : Vendre des prestations de service pour aider les entreprises à configurer l'outil selon leurs processus internes et former leurs employés à son utilisation.

    Hébergement Sécurisé : Cibler des entreprises soucieuses de la confidentialité de leurs données (qui refusent le cloud américain) en leur proposant un hébergement local et sécurisé de leurs données de projet.
