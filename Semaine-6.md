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
* Une classe est un type d'entité avec des attributs et des méthodes. En javascript, on utilise une fonction.
* Exemple :    


        var Voiture = function(poids, vitesse) {   // le constructeur  
         this.poids = poids; // son poids  
         this.vitesse = vitesse; // sa vitesse  
         this.avance = function() { // sa méthode pour avancer  
          console.log("vroum vroum");  
         }  
        }  

        var titine = new Voiture("1000", "50");
        titine.poids; // affiche 1000
        titine.vitesse; // affiche 50
        titine.avance(); // affiche "vroum vroum"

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
