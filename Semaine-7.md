# Semaine 7
## Objectifs 
* Continuer sur Javascript
* Consolider les acquis

## Lundi
### Correction des exercices rendus

### Restitution de la semaine : Qui? Quoi?

### Ajax
![C'est du propre](http://scrat.hellocoton.fr/img/classic/avis-ajax-5000-je-nettoie-tout-distribues-gratuitement-13137164.jpg)
* [D'habitude, sur une page web, le fonctionnement est asynchrone :](https://fr.wikipedia.org/wiki/Client-serveur) l'utilisateur clique, les infos sont envoyées par le navigateur puis traitées par le serveur web. Des infos sont renvoyées par le serveur web et affichées par le navigateur.
* Avec Ajax, des infos sont envoyées et traitées "en direct". 
* Un exemple? Sur un formulaire classique, vous remplissez les champs, cliquez sur le bouton et recevez des infos en retour (pour savoir si vous avez bien rempli le formulaire, par exemple). Avec Ajax, les infos sont envoyées au fur et à mesure que vous remplissez les champs, sans autre intervention de l'utilisateur. 
* Pour cela, il vous faudra donc du HTML (et du CSS pour que ce soit joli), du javascript (et l'objet [XMLHttpRequest](https://openclassrooms.com/courses/dynamisez-vos-sites-web-avec-javascript/xmlhttprequest-1)), maîtriser le DOM et connaître XML.

#### XML ?!
* XML reprend le même objectif que celui qu'on a vu pour JSON : stocker des données dans un fichier. Sauf qu'il utilise pour cela une syntaxe bien précise, avec notamment des balises (comme HTML). Ca donne quelque chose comme ça (en l'indentant, ce sera tout de suite plus lisible... comme HTML) : 

      `<?xml version="1.0"?>`
       `<contact-info>`
       `<name>Tanmay Patil</name>`
       `<company>TutorialsPoint</company>`
       `<phone>(011) 123-4567</phone>`
      `</contact-info>`

#### OK mais je fais comment pour gérer les traitements côté serveur? 
* [Avec jQuery, bien sûr!](http://www.alsacreations.com/article/lire/1161-json-ajax-jquery-jsonp-getjson.html)
* [L'API qui va bien](http://api.jquery.com/jquery.ajax/)

#### Des liens pour mieux comprendre
* [La page wikipedia](https://fr.wikipedia.org/wiki/Ajax_(informatique))
* [Soudain, tout devient plus clair](https://developer.mozilla.org/fr/docs/AJAX/Premiers_pas)
* [XML sur Openclassroom](https://openclassrooms.com/courses/structurez-vos-donnees-avec-xml/qu-est-ce-que-le-xml)
* [XML en détail](https://www.w3.org/XML/)
* [Présentation avec des bouts de PHP à ignorer poliment](http://boulogne.simplon.co/wp-content/uploads/2016/03/WEB-DATA-SERVER.pdf)
* [Une autre présentation avec du PHP](http://boulogne.simplon.co/wp-content/uploads/2016/02/ajax-with-jquery.pdf)
* [Une petite présentation d'Ajax](http://boulogne.simplon.co/wp-content/uploads/2016/02/Tutoriel-JQuery-Ajax-Introduction.pdf)

#### Exercices
##### Le formulaire client
Vous voyez la petite présentation d'Ajax juste au-dessus? Tentez le challenge à la fin de celle-ci.

##### Ajax et API
* [Avant de commencer : ExpressJs](http://expressjs.com/fr/)
* [Avant de commencer : ExpressJS sur OC](https://openclassrooms.com/courses/des-applications-ultra-rapides-avec-node-js/le-framework-express-js)
* [Pour récupérer les sources de l'exercice](https://github.com/SimplonSt-Gaudens/Ajax-et-API.git)

##### Blog
* [Sources de l'exercice](https://github.com/SimplonSt-Gaudens/AjaxBlog)