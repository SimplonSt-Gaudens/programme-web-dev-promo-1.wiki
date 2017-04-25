# Semaine 19
## Objectif
* Retrouver la programmation objet
* Appliquer avec PHP

## Lundi
### Choisir les présentations de vendredi
* Lesly : Aurelia
* Raph : codepen projects
* Kevin : Modernizr
* Quentin : Tachyons

![POO](https://media.giphy.com/media/xT0BKmlssbs8Efrt60/giphy.gif)

### Programmation orientation objet

#### Au menu
* inheritance
* encapsulation
* overriding
* overloading

#### Exemple    
```  
class Vehicule {
private $poids;
private $vitesse;
public function avancer(){
	return "vroum vroum";
}

 public function __construct($pds,$v){
  $this->poids = $pds;
  $this->vitesse = $v;
  }
  
  public static function klaxonner(){
  	echo "pouet";
  }
  
  public function getPoids(){
  	return $this->poids;
  }
  
  public function setPoids($p){
  	$this->poids = $p;
  }
  
  public function getVitesse(){
  	return $this->vitesse;
  }
  
  public function setVitesse($v){
  	$this->vitesse = $v;
  }
}

$titine = new Vehicule(1000, 50);
echo $titine->avancer();
echo $titine->getPoids();

Vehicule::klaxonner();

class Voiture extends Vehicule {
	private $nbre_passagers;
	public function allumer_autoradio(){
		return "lalala";
	}
	
public static function klaxonner(){
  	echo "tut";
  }
	 public function __construct($pds,$v,$n){
	 	parent::__construct($pds,$v);
  $this->nbre_passagers = $n;
  }
	
public function getNbre_passagers(){
  	return $this->nbre_passagers;
  }
  
  public function setNbre_passagerse($n){
  	$this->nbre_passagers = $n;
  }
}

$ferrari = new Voiture(800, 100, 2);
echo $ferrari->avancer();
echo $ferrari->allumer_autoradio();
echo $ferrari->klaxonner();
```


#### Ressources
* [La doc PHP](http://php.net/manual/en/language.oop5.inheritance.php)
* [This time with PHP](https://github.com/simplonco/php-poo-training/blob/master/courses/Tutoriel%20PHP%20-%20Introduction%20%C3%A0%20la%20POO.pdf)
* [Classes abstraites et autres joyeusetés](https://github.com/simplonco/php-poo-training/blob/master/courses/Tutoriel%20PHP%20-%20POO%20partie%202.pdf)
* [Modèle MVC](https://github.com/simplonco/php-training/wiki/MVC---Training)
* [PHP et MVC](https://openclassrooms.com/courses/votre-site-php-presque-complet-architecture-mvc-et-bonnes-pratiques)
* [Un exemple](https://gist.github.com/MaximePawlakFr/0370f06181f4676f8aa990b8ac5d91f5)

### Liens
* [Intro à la POO en PHP](http://creersonsiteweb.net/page-php-programmation-orientee-objet)
* [Générer du HTML avec PHP](https://github.com/simplonco/php-training/wiki/Activit%C3%A9-POO:-Helpers-Class)
* [Autoload ou comment charger ses classes PHP](https://www.grafikart.fr/formations/programmation-objet-php/autoload)
* [POO PHP chez OC](https://openclassrooms.com/courses/programmez-en-oriente-objet-en-php/introduction-a-la-poo)
* [Wikipedia : POO](https://fr.wikipedia.org/wiki/Programmation_orient%C3%A9e_objet)

### Exercice
* [La  version facile](https://github.com/SimplonTlse02/php-strutils)

## Mardi
### Kata (PHP) 
[Des maths?!](https://github.com/simplonco/php-largest-series-product)

### Interlude : les procédures stockées
* [OC](https://openclassrooms.com/courses/administrez-vos-bases-de-donnees-avec-mysql/procedures-stockees)
* Créer une procédure stockée
```  
DELIMITER |
CREATE PROCEDURE afficher_race_selon_espece (IN p_espece_id INT)  
BEGIN
    SELECT id, nom, espece_id, prix 
    FROM Race
    WHERE espece_id = p_espece_id;  
END |
DELIMITER ; 
```  
* Utiliser une procédure stockée
```    
CALL afficher_race_selon_espece(1);
```   
OU
```  
SET @espece_id := 2;
CALL afficher_race_selon_espece(@espece_id);
```  


### ORM
* [La présentation qui va bien](https://slides.com/ldevernay/orm)

### Exercice
* [Plateforme de commerce](https://github.com/SimplonTlse02/php-rpgmgch)

## Mercredi
### Révisions

### Exercice
* Reprendre [l'exercice des randonnées à la Réunion](https://github.com/simplonco/php-training-mysql) et le refaire en suivant le modèle MVC. 

## Jeudi 
### Randori (PHP)  
Write a program that will convert a trinary number, represented as a string (e.g. '102012'), to its decimal equivalent using first principles.  
[More info](https://github.com/simplonco/php-trinary)

### MasterClass Symfony

## Vendredi
### Présentations
* Lesly : Aurelia

## Liens
### CV
* [Enjeux de l'insertion professionelle digitale](https://www.youtube.com/watch?v=t-DeT72Z2sc)
* [Les slides qui vont avec](https://prezi.com/i_mjb4m4x7_8/insertion-pro-digitale/)
* [Choisir sa future boîte en fonction des technos qu'elle utilise](http://www.welcometothejungle.co/stacks)
* [Portfolios](https://www.webdesignerdepot.com/2017/04/the-best-new-portfolio-sites-april-2017/)

### PHP
* [Faire des bots](https://botman.io/1.5/installation)

### SQL

### Javascript
* [ES6 : arrow functions](https://medium.com/javascript-scene/familiarity-bias-is-holding-you-back-its-time-to-embrace-arrow-functions-3d37e1a9bb75)
* [Comprendre React et Angular](https://www.sitepoint.com/choosing-between-react-and-angular)
* [es7 async functions](https://derickbailey.com/2017/04/18/you-need-es7s-async-functions-heres-why)
* [async iterators and generators](https://jakearchibald.com/2017/async-iterators-and-generators)
* [Random](https://github.com/Yomguithereal/pandemonium)

### HTML/CSS
* [Learn cool stuff](http://thecodeplayer.com/)
* **[Introduction to Sass](https://designmodo.com/introduction-sass/)**

### Git

### Game
* [Un moteur physique](http://piqnt.com/planck.js/)

### Design
* [Designing Dropbox](https://medium.com/dropbox-design/illustrating-a-more-human-brand-part-1-e1cfe3c28d9)
* [Free photos for creative use](http://join.deathtothestockphoto.com/)
* [Outil gratos pour les protos](https://zeplin.io/)

### Agile
* [Agile smells](https://github.com/ericsiber/agile-smells)
* [Scrum Day 2013](https://github.com/ericsiber/agile-smells/wiki/Scrum-Day-2013)
* [Agile Tour Toulouse 2013](https://github.com/ericsiber/agile-smells/wiki/Agile-Tour-Toulouse-2013)
* [Relecture de code](https://fr.slideshare.net/ericsiber/agile-laval-2016-la-relecture-de-code-avant-tout-des-pratiques)
* [TDD par la pratique](https://docs.google.com/presentation/d/1nVD5DP8Mf1GX_1L1_Ww1RhwkOBRHpb-WNDlPKy5n4kk/pub?slide=id.p)
* [Personal Kanban depuis les tranchées](https://fr.slideshare.net/ericsiber/personal-kanban-depuis-les-tranches-avec-trello-meetup-trello-france)
* [Eric Siber](https://eric.siber.fr/)

### MISC DEV
* [CodePen Projects](https://css-tricks.com/can-dos-codepen-projects/)
* [Silent teacher](http://silentteacher.toxicode.fr/)
* [DevArt](https://devart.withgoogle.com/fr)
* [Bonnes pratiques](http://www.webdesignertrends.com/2017/04/pratiques-web/)
* [App iOS pour apprendre à mieux coder](http://www.py-app.com/)
* [Une autre](https://getmimo.com/)

### MISC
* [Alternatives à Adobe Illustrator](https://onextrapixel.com/10-best-alternatives-to-adobe-illustrator/)