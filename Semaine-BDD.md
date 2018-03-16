# Projet# Persistance des données avec Node.js 
Ce projet va vous permettre d'explorer la sauvegarde de données depuis une application écrite en javascript, exécutée par nodeJs et ce en utilisant 3 bases de données différentes.

## Prérequis
* Node dernière version installée avec npx/npm/yarn 
* Des instances de serveur Mysql, MongoDb et une BDD SqLite
* Une interface graphique utilisateur pour chaque BDD ou avec vos petits doigts en ligne de commande.

## Objectifs
* Acquérir le savoir pour interagir avec une BDD depuis un serveur Node. 
* Renforcer la connaissance des systèmes de persistances disponibles en travaillant sur Mysql, sqLite et MongoDb.
* Etre capable de choisir un système de persistance adapté.

## Contexte
Une application doit être capable de fournir le dernier état connu du système après un redémarrage.

## Intention
Etre capable de persister des données depuis un applicatif Node.

## Compétences concernées
* C2 : Concevoir une base de données
* C3: Mettre en place une base de données
* C5 : Développer des composantes d’accès aux données.

## Critères de réussite
* Le projet est bien présent dans un repo github dont le lien est fourni par l’apprenant. 
* Les différents commits réalisés correspondent bien aux différentes étapes du projet. 
* Le README comporte le quick start du projet qui détaille l'installation et la prise en main de l’applicatif.
* Je peux ajouter et supprimer un post.
* Je peux ajouter un commentaire sur un post.
* Je peux voir la liste des posts d’un utlisateur.
* Les modèles de conception des bases sont présents dans le github.
* Le Kaban réflète bien le déroulement du projet
* Le journal de bord est bien incrémenté chaque jour.
* Chaque groupe a vu au moins deux systèmes de persistance et les trois systèmes de persistance ont été couverts par l’ensemble des projets des apprenants.

## Livrables
* Adresse du repo github.
* Modèles de conception.
* Hébergement sous Heroku

DeadLine ??.??.2018

A envoyer par mail :  simplon_stgau_formateurs@framalistes.org

## Réalisations attendues
Réaliser un applicatif node qui permet de gérer un blog :
* Ajouter/supprimer un post pour un utilisateur, 
* Ajouter/supprimer un commentaire sur un post.
* Afficher la liste des post d’un utilisateur.

## Conseils
* Faire des synchronisations régulières que vous fixez à l'avance
* Faire et seulement faire ce qui est demandé (garder le focus sur le métier à implémenter).
* Prendre le temps de bien se répartir le travail
* Aider les autres
* Garder son calme et rester professionnel
* Bien définir les tâches de chacun
* Jouer collectif, seul vous n'irez pas loin
* N’oubliez pas que vous avez d’autres exercices et projets à rendre

## Bonus
* Afficher la liste des 10 derniers posts.
* N’afficher que des posts publiés
* Gérer les utilisateurs dans la Bdd
* Comment améliorer le chainage des requêtes ?
* Pouvoir changer facilement le système de persistance utilisé par l’applicatif en une ligne de code.

## Planning de la semaine
Travail de groupe : 3 groupes de 5.
### Jour 1 : Connexion à une des trois Bdd
* Retour des formateurs sur la semaine précédente : 15 min.
* Brainstorming 10 min.: Qu'est-ce qu'une BDD et pourquoi vous fait-on travailler sur trois BDD différentes ?
* Atelier 15 min.: rechercher des liens de références pertinents.
* Constitution des groupes : 5 min.
* Choix des deux Bdd du projet
* Modélisation de la table post
* Création de la table
* Script d’établissement de la connexion
* Debriefing : 15 min avant la fin
### Jour 2 : Insertion/suppression d’un post
* Stand Up : 15 min.
* Insertion d’un post
* Suppression d’un post
* Organisation du code pour traiter plusieurs commandes (réflexion stratégique)
* Debriefing : 15 min avant la fin
### Jour 3 : Insertion des commentaires et afficher la liste des posts d’un user
* Stand Up : 15 min.
* Modéliser la table commentaire
* Création de la table
* Insertion d’un commentaire
* Debriefing : 15 min avant la fin
### Jour 4 : Réitérer l’exercice sur la deuxième Bdd choisie par le groupe
* Stand Up : 15 min.
### Jour 5: 
* Stand Up : 15 min.
* Présentation mysql
* Présentation sqLite
* Présentation mongoDb
