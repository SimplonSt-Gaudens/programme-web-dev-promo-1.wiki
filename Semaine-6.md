# Semaine 6
## Objectifs 
* Revoir les bases de Js
* Aborder la Programmation Orientée Objet
* Découvrir le webdesign et l'ergonomie

## Lundi
### Correction des exercices rendus

### Restitution de la semaine : Qui? Quoi?

### Les bases de Js
* [Au cas où, on reprend du début.] (http://jstherightway.org/)

### Programmation Orientée Objet
![POO](http://t1.gstatic.com/images?q=tbn:ANd9GcTIA_mgUb46gZvViMuIZFJYbOUgFQctUk3MSJAD9_sWj0hieRCLLp4-PjA)
#### Classes
* Petit rappel : jusque-là tout était simple. Les attributs (= variables) sont des objets. Les fonctions sont des actions. 
* Une classe est un type d'entité avec des attributs et des méthodes. On utilise donc des variables pour représenter les attributs (poids, vitesse) et des fonctions pour modéliser les méthodes (avance). Pour modéliser une  classe en javascript, on utilise... une fonction.
![I quit](https://cdn.meme.am/cache/instances/folder986/58150986.jpg)
* Exemple :    


        var Vehicule = function(poids, vitesse) {   // le constructeur  
         this.poids = poids; // son poids  
         this.vitesse = vitesse; // sa vitesse  
         this.avance = function() { // sa méthode pour avancer  
          console.log("vroum vroum");  
         }  
        }  

        var titine = new Vehicule("1000", "50");
        titine.poids; // affiche 1000
        titine.vitesse; // affiche 50
        titine.avance(); // affiche "vroum vroum"

* Hé oui, dans javascript, on peut créer une fonction dans une autre fonction. Mieux que ça, on peut modifier une fonction à la volée. 
* On continue l'exemple précédent :
    
          Vehicule.prototype.klaxonne = function() { console.log("Pouet") }; // On ajoute une méthode  
           titine.klaxonne(); // affiche "Pouet". Miracle!  

* Notion importante : le prototype. C'est là-dedans que sont stockées les propriétés "par défaut" d'une classe. Par exemple, si j'appelle une fonction d'un objet mais que javascript ne la trouve pas sur celui-ci, elle va regarder dans son prototype, qu'elle hérite de son constructeur.
![WTF](http://www.stephanemanet.com/wp-content/uploads/wtf.jpg)  
* Ca ira mieux avec un exemple. Promis. Reprenons titine où nous l'avions laissée.  

        var porsche = new Vehicule();
        porsche.avance = function() { console.log("vrouuuuuuum !") }; // une porsche qui avance fait plus de bruit qu'un véhicule standard

        titine.avance(); // Cette méthode n'a pas été redéfinie dans titine, on se base sur le prototype hérité de Vehicule. On affiche donc "vroum vroum"
        porsche.avance(); // Cette méthode a été redéfinie spécialement pour la porsche. On affiche "vrouuuuuuum !"

* Là-dessus, on va ajouter la notion d'héritage. Une classe hérite d'une autre classe. Autrement dit, elle peut utiliser les mêmes attributs et méthodes que la classe dont elle hérite. 
* Exemple : la voiture est un type de véhicule. Elle a un poids, une vitesse et peut avancer et klaxonner.
 
          Voiture.prototype = new Vehicule();        
          Voiture.prototype.constructor=Voiture;       
          function Voiture(poids, vitesse, nombre_passagers){ 
          this.nombre_passagers=nombre_passagers;
          this.allume_autoradio = function() { // méthode pour allumer l'auto-radio  
          console.log("lalala");  
         }  
          } 
* Et on peut même modifier les méthodes héritées!
 
         Voiture.prototype.freiner = function(){
             console.log("gniiii");
         }

* Ou les surcharger (= redéfinir).

         Voiture.prototype.avancer = function(){
              console.log("vroum");
         }

* Au final, on a donc : 

         var coccinelle = new Voiture(500, 50, 4);
         coccinelle.avancer(); // affiche "vroum"
         coccinelle.allume_autoradio(); // affiche "lalala"
         coccinelle.freiner(); // affiche "gniii"

* Mais attention!

         var trotinette = new Vehicule(5, 20);
         trotinette.avancer(); //affiche "vroum vroum"
         trotinette.allume_autoradio(); // undefined!

* Vous faites la même chose avec la classe Camion?


#### Le plein de liens
* [Introduction sur MDN] (https://developer.mozilla.org/fr/docs/Web/JavaScript/Introduction_%C3%A0_JavaScript_orient%C3%A9_objet)
* [Kingdom of Nouns] (http://steve-yegge.blogspot.fr/2006/03/execution-in-kingdom-of-nouns.html)
* [Grafikart : POO en Js] (https://www.grafikart.fr/tutoriels/javascript/poo-javascript-object-466)
* [Openclassrooms] (https://openclassrooms.com/courses/dynamisez-vos-sites-web-avec-javascript/les-objets-5)
* [Le chapitre POO dans Eloquent Javascript] (http://fr.eloquentjavascript.net/chapter8.html)
* [POO, prototype et Js] (http://sebastien-dupire.info/faire-de-la-poo-avec-javascript.html)
* [Prototypage et héritage] (http://blog.xebia.fr/2013/06/10/javascript-retour-aux-bases-constructeur-prototype-et-heritage/)

### Exercices
#### Exemple 1   
Créez une classe Chrono avec :

* une méthode start()
* une méthode pause()
* une méthode stop()
* une propriété currentTime    

#### Exemple 2
Créez une classe Produit :
* nom
* prix  

Créez une classe Panier avec :
* une méthode ajoute( produit )
* une méthode retire( produit )
* une proprieté totalHT
* une proprieté totalTTC  

**Utilisation :** ajouter ce qu'il faut à ce code de base pour qu'il fonctionne.

    var baguette = new Produit( 'Baguette', 0.85); // prix HT
    var croissant = new Produit( 'Croissant', 0.80);

    var panier = new Panier();
    panier.ajoute(baguette);
    panier.ajoute(croissant);

    console.log(panier.totalHT);
    console.log(panier.totalTTC);   

**Bonus :** reprendre cet exemple en ajoutant une classe Viennoiserie qui hérite de la classe Produit en lui ajoutant l'attribut booléen _frais_. 

## Mardi
### Kata
* Rédigez une fonction expandedForm qui écrive un nombre sous sa forme développée.
* **Exemple **: 

        expandedForm(12); // Should return '10 + 2*1'
        expandedForm(42); // Should return '4*10 + 2*1'
        expandedForm(70304); // Should return '7*10000 + 3*100 + 4*1'   


### Quelques vidéos pour se changer les idées
* [Les gardiens du nouveau monde] (https://www.youtube.com/watch?v=t5tBsVX5g0g)
* [Aaron Schwartz] (https://www.youtube.com/watch?v=gpvcc9C8SbM)

### Il est de retour!
![Killer tomatoes](https://images-na.ssl-images-amazon.com/images/M/MV5BOTExZmViMGYtNTBiMy00NmJlLThkNmEtOWFiMWVjMmZmOGUxXkEyXkFqcGdeQXVyMTQ2MjQyNDc@._V1_UX182_CR0,0,182,268_AL_.jpg)
#### Développez une appli pour gérer votre Pomodoro. 
![Screencap](https://camo.githubusercontent.com/c95df0dc2e865b83bc11ff68c99b1eb6cf032337/68747470733a2f2f7777772e657665726e6f74652e636f6d2f6c2f41414534657048486234564f3636514a75682d656b684e43647155722d7065454a6f4d422f696d6167652e706e67)
* décider de la tâche à effectuer ;
* démarrer le minuteur (25 minutes) ;
* travailler sur la tâche jusqu'à ce que le minuteur sonne et la noter comme faite ;
* prendre une courte pause (5 minutes) ;
* tous les quatre pomodori prendre une pause un peu plus longue (15-20 minutes).
* Bonus : utilisez la méthode Pomodoro pour travailler sur ce projet. 


## Mercredi
### Révisions

## Jeudi
### Programmation Orientée Objet

Nous avons vu comment les Objects permettent de définir des "structures" de données,
constituées d'un ensemble de *propriétés*, des variables appartenant à l'objet lui même'.

```javascript
var article = {
	id:1249,
	titre:"Insolite : il décrit un article de blog en javascript",
	categorie:"Web",
	tags:["Javascript","Orienté Objet"],
	contenu:"Quentin Galamond s'est aperçu un jour que le contenu d'une page HTML, ses tags, pouvait être représenté sous forme d'objet javascript...",
	dataPublication:"2015-12-05",
	dataModification:"2015-12-09",
	auteur:{
		id:4,
		nom:"Diaz",
		prenom:"Joe",
		mail:"jdiaz@me.com"
	},
	commentaires:[]
};
```
Nous avons vu que ces propriétés pouvaient contenir toutes sortes de valeurs : chaines des caractères, des nombres, des tableaux, des objets,...
et **même des fonctions**.

En Javascript, les fonctions sont des objets comme les autres.

```javascript

var chrono = {
	currentTime: 0,
	start:function(){
		console.log('start...');
	},
	pause:function(){
		console.log('pause...');
	},
	stop:function(){
		console.log('stop...');
	}
}
chrono.start();
```

```javascript

var Timer = function(){
  this.currentTime = 0;
	this.start = function(){
		console.log('T.start...');
	};
};

var t = new Timer();
t.start();

var t2 = new Timer();
t2.currentTime++;
console.log('t', t.currentTime, 't2', t2.currentTime);

// Timer.prototype permet de rajouter
Timer.prototype.pause = function(){
  console.log('pause');
};

t.pause();
t2.pause();
```

Pour le JS orienté objet mieux vaut se diriger vers l'EcmaScript 2015 (aka ES2015 aka ES6), voire [Typescript](http://www.typescriptlang.org)

## [Ecmascript 2015](http://es6-features.org)

ES2015 rajoute un certain nombre de fonctionnalités et de sucres syntaxiques

[BabelJS](http://www.babeljs.io) » *transpiler* / traducteur ES2015 vers "vieux javascript'"

[Principales nouveautés de ES2015 :fr:](http://ronanlevesque.fr/articles/les-principales-nouveautes-de-es6/)

[Introduction au JS de demain :fr:](https://www.wanadev.fr/introduction-a-ecmascript-6-le-javascript-de-demain/)

## Typescript

TypeScript est une extension de JS et de ES6. La particularité de TS est d'offrir un système de typage.

En Typescript, les variables ont des types définis "une fois pour toutes".
Quand on déclare une variable on indique ce qu'elle contiendra ( string, number, Array, ...) est toute incohérence
sera en mesure d'être détectée.

Cela permet notamment une meilleure détection erreurs pendant le développement, mais aussi des
IDE plus "pratiques" ( auto-complétion, refactoring automating ... ).

- :fire: [:memo: Typescript Quick Start](http://www.typescriptlang.org/Tutorial)

- [:memo: Visual Studio Code](https://code.visualstudio.com) : meilleur éditeur (gratuit) pour Typescript

- [:memo: Introduction à typeScript :fr:](http://yahiko.developpez.com/tutoriels/introduction-typescript/)
