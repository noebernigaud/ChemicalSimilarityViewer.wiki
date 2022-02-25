***
# Application Visualisation 2D des similarités entre molécules
***
Ce projet, qui vise à développer un service permettant de comparer la similitude de molécules, est réalisé dans le cadre de l'U.E _Travail Encadré d'études et de Recherche_ (ou _TER_) à l'Université de Nice, en Master 1 d'Informatique.

## **Sommaire**

* 1- [Présentation des membres](https://github.com/FabriceCamilleri/ChemicalSimilarityViewer/wiki/#présentation-des-membres)

### Présentation des membres

Les membres constituant l'équipe de développement sont :  
- Noé Bernigaud et Antoine Venturelli, tout deux étudiants en Master 1 Informatique à Nice et ayant pour encadrant Fabrice Camilleri, Datascientist chez Bayer.

# Structure et Architecture

### Structure des dossiers:

ChemicalSimilarityViewer<br>
├── backend<br>
│   ├── app.py<br>
│   ├── _databaseUser (optional)_<br>
│   │   └── init_dbU.py<br>
│   │   └── shemaU.sql<br>
│   │   └── databaseU.db<br>
│   ├── _databaseMolecules (optional)_<br>
│   │   └── init_dbMol.py<br>
│   │   └── shemaMol.sql<br>
│   │   └── databaseMol.db<br>
│   ├── tools<br>
│   │   └── parseur.py<br>
│   │   └── algo.py<br>
│   │   └── graphBuilder.py<br>
├── frontend<br>
│   ├── templates<br>
│   │   └── index.html<br>
│   ├── App.css<br>
│   ├── App.js<br>
└── README.md<br>