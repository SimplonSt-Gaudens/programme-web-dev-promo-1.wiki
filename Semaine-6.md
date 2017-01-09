# Semaine 6
## Objectifs 
* Revoir les bases de Js
* Aborder la Programmation Orientée Objet
* Découvrir le webdesign et l'ergonomie

## Lundi
### Correction des exercices rendus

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
