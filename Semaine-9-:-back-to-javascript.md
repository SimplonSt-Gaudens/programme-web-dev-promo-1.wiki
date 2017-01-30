# Semaine 9
## Objectifs 
* Retour sur javascript mais aussi HTML/CSS
* Voir les formulaires
* Le retour d'Ajax

## Lundi
### Correction des exercices rendus

### Restitution de la semaine : Qui? Quoi?

### DRY : Don't Repeat Yourself
####Création d'un "template" / *boilerplate* de dossier pour nouveau projet web####

L'idée est de mettre en pratique le principe du **DRY**. Il est nécessaire d'essayer de **repenser et d'améliorer continuellement ses méthodes, outils, organisation...** (  sans non plus y passer tout son temps... :) )

Le développement d'un projet web comporte un certain nombre de tâches répétitives.
Il existe de nombreux outils, gratuits et opensource (ou pas) qui peuvent nous aider à gagner du temps.
Toutefois, même si l'intégration dans son workflow, d'outils standards/référence, "prêt à l'emploi", est progressivement nécessaire, il peut être utile d'apprendre à se créer ses propres "outils".

+ création d'un dossier avec fichiers de base:
	+ style-base.css : définition des régles de styles *systèmatiques* cf [CSSReset]
	+ scripts-base.js : avec des fonctions raccourcies ou utilitaires "à la jQuery" ( ex : des fonctions byId(), byTag()... )
	+ index.html intégrant les fichiers css et js

+ initialisation git du dossier, et dépôt sur github

+ pour utiliser le template :
	- cloner le projet depuis github `git clone http://github.com/VOUS/PROJET.git`
	- supprimez le .git `rm -rf dossier_template/.git`
	- renommez le dossier chargé `mv dossier_template/ nouveauProjet/`
	- initialisez git dans le nouveau dossier `cd nouveauProjet/ ; git init`

L'utilisation de ce template pourra être simplifiée en créant par exemple un alias pour lancer toutes ces instructions en une commande.
Cela constitue également un petit préambule à l'utilisation des outils d'automatisation front-end modernes ( NPM, Webpack, Grunt, Gulp, ... ).

### Les formulaires
On va trouver plein de types de champs : 
* range
* color
* hidden
* time
* datetime
* number
* search
* tel
* url

#### Quelques liens
* [Tuto](https://developer.mozilla.org/en-US/docs/Learn/HTML/Forms/My_first_HTML_form)
* [Types de champs](https://www.tutorialspoint.com/html/html_forms.htm)
* [Validation de formulaire](https://developer.mozilla.org/fr/docs/Web/Guide/HTML/Formulaires/Validation_donnees_formulaire)

### Exercice  
* Créez un formulaire d'inscription. Dans celui-ci l'utilisateur est invité à saisir : nom, prénom, login (ne doit pas déjà être utilisé), sexe (bouton radio), mot de passe (au moins huit caractères dont au moins une majuscule, un caractère spécial et un chiffre), date de naissance, ville, mail (valide), url de son site (valide), ses hobbys (max 200 caractères), son numéro de téléphone (XX.XX.XX.XX.XX) ainsi que sa couleur préférée. Bonus : implémenter l'autocomplétion pour la ville. Bonus 2: pas besoin de soumettre le formulaire pour valider les champs.  
* Stocker les données récupérées (dans un JSON, par exemple). Ce peut être l'occasion de jeter un oeil au localStorage introduit par HTML5.
* Créez un formulaire de connexion. L'utilisation saisit un login et un mdp. Si les deux correspondent, on l'autorise à se connecter et on l'accueille avec un message du type : "Bienvenue <prénom> <nom>".

## Mardi
### Kata 

### Exercice
* [Retour au blog](https://github.com/SimplonSt-Gaudens/AjaxBlog) : développez un mini-moteur de blog permettant de créer et de modifier des articles. La liste des billets et de leurs liens doit être stockées dans un fichier JSON. 
* Implémentez les pages d'inscription et de connexion développées lundi. N'importe qui peut lire les billets mais seul un utilisateur connecté peut créer un nouveau billet. 

## Mercredi
### Révisions pour ceux qui veulent

### [Mini-CRM](https://github.com/SimplonSt-Gaudens/Mini-CRM-1) : cette fois, c'est la bonne!

## Jeudi
### Randori

## Vendredi
### Restitutions