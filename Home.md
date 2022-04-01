***
# Application Visualisation 2D des similarités entre molécules
***
Ce projet, qui vise à développer un service permettant de comparer la similitude de molécules, est réalisé dans le cadre de l'U.E _Travail Encadré d'études et de Recherche_ (ou _TER_) à l'Université de Nice, en Master 1 d'Informatique.

## **Sommaire**

* 1- [Présentation des membres](https://github.com/FabriceCamilleri/ChemicalSimilarityViewer/wiki/#présentation-des-membres)
* 2- [Environnement technique](https://github.com/FabriceCamilleri/ChemicalSimilarityViewer/wiki/#environnement-technique)
* 3- [Structure et architecture](https://github.com/FabriceCamilleri/ChemicalSimilarityViewer/wiki/#structure-et-architecture)

## Présentation des membres

Les membres constituant l'équipe de développement sont :  
- Noé Bernigaud et Antoine Venturelli, tout deux étudiants en Master 1 Informatique à Nice et ayant pour encadrant Fabrice Camilleri, Datascientist chez Bayer.


## Environnement technique
- Outils de programmation : Python (version 3.10), Flask, JavaScript (React)
- Environement de développement : Visual Studio Code
- Gestionnaire de versions : Github

## Structure et architecture

Schéma UML            |  Diagramme de séquence | Architecture Dossiers
:-------------------------:|:-------------------------:|:-------------------------:
<img src="https://github.com/FabriceCamilleri/ChemicalSimilarityViewer/blob/main/Images/UML.PNG" alt="Schéma UML" width="500"/> |  <img src="https://github.com/FabriceCamilleri/ChemicalSimilarityViewer/blob/main/Images/DiagrammeSequence.PNG" alt="Diagramme de séquence" width="500"/> | <img src="https://github.com/FabriceCamilleri/ChemicalSimilarityViewer/blob/main/Images/StructureDossiers.png" alt="Architecture Dossiers" width="500"/>

## Organisation du projet

Pour l'organisation du projet, nous avons décidé de nous rapprocher au plus possible du modèle "Scrum". Ce choix d'organisation nous permet de respecter la méthode agile et ainsi de s'adapter aux besoin évoluant du "product owner", ici l'encadrant. De plus, cette méthode est moderne et très utilisée en entreprise.

Dans le cadre de notre projet, chaque sprint a une durée d'une semaine. A chaque meeting avec l'encadrant sont effectué les différentes composantes de la méthode Scrum :
* Sprint review : présentation de ce qui a été développé pendant le sprint en cours.
* Sprint planning : planification de ce qui va être développé durant le prochain sprint.
* Sprint retro : discussion sur le sprint en cours et exploration d'idées pour s’améliorer.
* Daily scrum : impossible à faire avec uniquement un meeting par semaine. Sert à échanger ce que l'on a fait dans la journée, et discuter des tâches difficiles.
<br>
<img src="https://github.com/FabriceCamilleri/ChemicalSimilarityViewer/blob/main/Images/scrum.jpg" alt="Architecture Dossiers" width="500"/>

## Versions du projet

choix techno:
-flask: simple pour le backend, s'associe bien avec l'aglorithme déjà ecrit en python, bien documenté, gratuit, populaire
-reactjs: pas besoin de reload la page, permet interaction facile avc flask, l'encandrant voulait des choses interactives, bien documenté, gratuit, populaire