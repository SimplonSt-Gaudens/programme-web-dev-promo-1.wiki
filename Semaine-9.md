## Recap du fonctionnement d'un formulaire
action
input :
range
color
hidden
time
datetime
number
search
tel
url
name
labels
event.preventDefault()


Si besoin, utiliser AJAX.

Exos : 
* https://github.com/SimplonTlse02/fake-profile
* Créer une interface d'inscription (login, mdp, mail, etc) et une autre de connexion (login, vérif mot de passe). --> inscription sur plusieurs pages, validation en live dès qu'on quitte un champ. L'utilisateur doit toujours savoir où il en est de la saisie.


## Js avancé
* événements
* Reset css
* C'est quoi un reset ?

[bind](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function/bind)
[apply](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function/apply)
[call](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function/call)


## Bref retour sur HTML/CSS
Exo : Créer un génrateur de couleur avec des inputs range avec une valeur minimum de 0 et maximum de 255 qui changera la couleur de fond en fonction des valeurs choisis.

[Couleurs en CSS](http://www.quackit.com/css/css_color_codes.cfm)

## NodeJs
[exo](https://github.com/SimplonTlse02/what-a-day)

## DRY : Don't Repeat Yourself
####Création d'un "template" / *boilerplate* de dossier pour nouveau projet web####

L'idée est de mettre en pratique le principe du **DRY**. Il est nécessaire d'essayer de **repensez et d'améliorez continuellement ses méthodes, outils, organisation...** (  sans non plus y passer tout son temps... :) )

Le développement d'un projet web comporte un certain nombre de tâches répétitives.
Il existe de nombreux outils, gratuits et opensource, ou pas, qui peuvent nous aider à gagner du temps.
Toutefois, même si l'intégration dans son workflow, d'outils standards/référence, "prêt à l'emploi", est progressivement nécessaire,
 il peut être utile d'apprendre à se créer ses propres "outils".

+ création d'un dossier avec fichiers de base:
	+ style-base.css : définition des régles de styles *systèmatiques* cf [CSSReset]
	+ scripts-base.js : avec des fonctions raccourcis "à la jQuery" ( ex : des fonctions byId(), byTag()... )
	+ index.html intégrant les le fichier css et js

+ [initialisation git du dossier, et dépôt sur github](https://github.com/Simplon-lyon/dev-web/wiki/Git)

+ pour utiliser le template :
	- cloner le projet depuis github `git clone http://github.com/VOUS/PROJET.git`
	- supprimez le .git `rm -rf dossier_template/.git`
	- renommez le dossier chargé `mv dossier_template/ nouveauProjet/`
	- initialisez git dans le nouveau dossier `cd nouveauProjet/ ; git init`

L'utilisation de ce template pourra être simplifiée en créant par exemple un alias pour lancer toutes ces instructions en une commande.
Cela constitue également un petit préambule à l'utilisation des outils d'automatisation front-end modernes ( NPM, Webpack, Grunt, Gulp, ... ).

https://github.com/SimplonTlse02/programme-dev-web/wiki/Semaine-07-Projets-Js-avances