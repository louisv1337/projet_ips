# Projet IPS
Ce projet calcule l'IPS par niveau d'enseignement

## Les données
Les données sont à copier dans le dossier `/data`.

- `data/ips-colleges-rhone.csv` contient les données IPS pour les collèges du Rhone, source (DEPP, data.education.gouv.fr), licence (Licence Ouverte 2.0).
Une ligne représente les données IPS pour un collège du Rhone

- `data/ips-lycees-rhone.csv` contient les données IPS pour les lycées du Rhone,source (DEPP, data.education.gouv.fr), licence (Licence Ouverte 2.0).
Une ligne représente les données IPS pour un lycée du Rhone

## Installer    
Avec uv :
`uv venv`
`uv pip install -r .\requirements.txt`


## Lancer
`uv run python main.py`
La sortie est un fichier ` synthese.csv` à la racine du projet