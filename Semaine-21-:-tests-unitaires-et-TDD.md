# Semaine 21
## Objectifs
* Comprendre les tests unitaires
* Faire du TDD
* Acquérir de nouveaux réflexes

Note : cette semaine, nous verrons les tests via PHP. Sachez qu'il existe des outils similaires à ceux présentés pour javascript. 

## Mardi
### Présentation des projets
### Kata (PHP) : Change  
[Instructions](https://github.com/simplonco/php-change)

### Choisir les présentations de vendredi

### Tests unitaires
Dans l'ordre : 
* Installez [PHPUnit](https://phpunit.de/getting-started.html).

#### Ressources
* [Pourquoi?](https://gundars.me/php/unit-testing-php-big-picture/)
* [Petite présentation](https://docs.google.com/presentation/d/1nVD5DP8Mf1GX_1L1_Ww1RhwkOBRHpb-WNDlPKy5n4kk/pub?slide=id.g3b748d68a_00)
* [Le cas PHPUnit](http://slides.com/johnnorton/be-nice-to-future-you-write-unit-tests-with-phpunit#/)
* [Plein de présentations](https://phpunit.de/presentations.html)


### TDD   
#### Cycle itératif
* Créer un test sur un (et un seul) aspect du programme
* S'assurer que le test échoue comme prévu
* Ecrire juste assez de code pour que le test passe
* Refactoring jusqu'à ce que le code soit assez simple
* Retour à la première étape

#### Quelques conseils
* Un bug qui apparaît = (au moins) un test unitaire qui manque.
* Attention : tout au long du cycle de vie du projet, veiller à bien créer un test unitaire également en cas de bug!    
* Une modif de code => dérouler à nouveau TOUS les tests unitaires.
* Dans l'idéal le code de chaque test unitaire permet à lui seul de comprendre à quoi sert celui-ci.

#### Ressources
* [TDD](https://martinfowler.com/bliki/TestDrivenDevelopment.html)
* [Les katas pour apprendre le TDD](http://www.peterprovost.org/blog/2012/05/02/kata-the-only-way-to-learn-tdd)
* [Topo Agile](http://referentiel.institut-agile.fr/tdd.html)
* [Critères pour mesurer la simplicité du code](http://referentiel.institut-agile.fr/simplicite.html)

### Exercice
* [Calculator](https://github.com/ldevernay/UnitTestCalculator)

### Ressources


## Mercredi
### Révisions
### Exercice  
Vous vous souvenez toujours de [l'exercice sur les randonnées à la Réunion](https://github.com/simplonco/php-training-mysql)?  
Ajoutez les tests unitaires!

## Jeudi 
### Randori (PHP)
* 1+1 = 2
* 2+7 = 11
* 9+9 = 22
* 40+5 = 55

Réalisez le programme correspondant en TDD.

### Exercice : ToDoList  
Faites une ToDoList, en mode TDD.
* Un utilisateur doit pouvoir ajouter, modifier, marquer comme "terminée" ou supprimer une tâche dans une liste.
* Un utilisateur doit pouvoir filtrer les tâches d'une liste en fonction de leur état ("terminée" ou "en cours").
* Un utilisateur doit pouvoir ajouter ou supprimer une liste (et agir sur les tâches dans celle-ci). 
* Les tâches et listes doivent être stockées en BDD.
* Un ORM peut être implémenté afin de se faciliter la vie. Voire même un framework PHP. 

* Bonus : vous êtes bien partis, refaites Trello (ou pas).

## Vendredi
### Présentations


## Liens
### CV

### PHP

### SQL

### Javascript

### HTML/CSS

### Git

### Design

### MISC DEV

### MISC
