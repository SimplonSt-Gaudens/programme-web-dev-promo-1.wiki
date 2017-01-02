# Semaine 4
## Objectifs 
* Revoir les bases de Js
* Réaliser un programme complet
* Se faciliter la vie avec jQuery  

### Mardi
#### Kata
En Javascript, écrire une fonction “masquer()” telle que : 
* 1 string en entrée
* remplace tous les caractères sauf les 4 derniers par “#”

#### Quelques notions essentielles pour la suite
Les types en Js
`// Dans l'adresse du navigateur tapez about:blank`
`// Ouvrir la console dév.`
`var a = "hello";`
`a;`

`typeof a;`

`var b;`
`typeof b;`

`var c = function(){};`
`typeof c;`
`typeof c();`

`var d = function(){return 1;};`
`typeof d;`
`typeof d();`

`var e = function(){return "hello";}`
`typeof e();`

`typeof 1;`
`typeof "1";`

`1 === "1"`
`1 == "1"`
La coercission
/*
Dans un nouveau fichier pareil.js
créer une fonction qui prend deux arguments, et qui
console.log("le type est le meme") si le type 
des deux variable est similaires 
*/
if(parseInt("32", 10) === 32) {}
if("32" == 32) {}

// correction
function pareil(a, b) {
    if (typeof a === typeof b) {
        console.log('le type est le meme')
    } else {
        console.log('le type est different')
    }
}

pareil(2, 3); // le type est le meme
pareil(2,"2"); // le type est différent

#### Show & tell
Node.js, c'est quoi?  

#### Manipuler le DOM
* [Présentation](http://boulogne.simplon.co/wp-content/uploads/2015/12/Tutoriel-Javascript-DOM.pdf)
* [Tester en ligne : HyperDev!](https://gomix.com/)  

#### Exercices
* http://www.w3resource.com/javascript-exercises/javascript-dom-exercises.php
* [La calculatrice node.js] (https://github.com/SimplonSt-Gaudens/calc-node-correction)

#### Correction des exercices rendus   

### Mercredi
#### jQuery, c'est parti!
* [Présentation] (http://boulogne.simplon.co/wp-content/uploads/2016/01/Tutoriel-Javascript-JQuery-Consolidation.pdf)
* [Codecademy] (https://www.codecademy.com/learn/jquery)
* [Site de référence] (http://learn.jquery.com/about-jquery/how-jquery-works/)  
* [Tutoriels pour jQuery] (https://www.grafikart.fr/tutoriels/jquery)

### Jeudi
#### Randori
En Javascript, écrire une fonction “maxEtMin()”telle que : 
* 1 string constitué de chiffres séparés par des espaces en entrée
* renvoie un string contenant le nombre le plus haut ainsi que le plus bas

**Exemple**
* maxEtMin("1 2 3 4 5"); // return "5 1"
* maxEtMin("1 2 -3 4 5"); // return "5 -3"
* maxEtMin("1 9 3 4 -5"); // return "9 -5"  


### Vendredi



