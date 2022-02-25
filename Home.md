***
# Application Visualisation 2D des similarités entre molécules
***
Ce projet, qui vise à développer un service permettant de comparer la similitude de molécules, est réalisé dans le cadre de l'U.E _Travail Encadré d'études et de Recherche_ (ou _TER_) à l'Université de Nice, en Master 1 d'Informatique.

## **Sommaire**

* 1- [Présentation des membres](https://github.com/FabriceCamilleri/ChemicalSimilarityViewer/wiki/#présentation-des-membres)

### Présentation des membres

Les membres constituant l'équipe de développement sont :  
- Noé Bernigaud et Antoine Venturelli, tout deux étudiants en Master 1 Informatique à Nice et ayant pour encadrant Fabrice Camilleri, Datascientist chez Bayer.

### Structure et Architecture

#Structure des dossiers:

ChemicalSimilarityViewer
├── backend
│   ├── app.py
│   ├── _databaseUser (optional)_
│   │   └── init_dbU.py
│   │   └── shemaU.sql
│   │   └── databaseU.db
│   ├── _databaseMolecules (optional)_
│   │   └── init_dbMol.py
│   │   └── shemaMol.sql
│   │   └── databaseMol.db
│   ├── tools
│   │   └── parseur.py
│   │   └── algo.py
│   │   └── graphBuilder.py
├── frontend
│   ├── templates
│   │   └── index.html
│   ├── App.css
│   ├── App.js
└── README.md