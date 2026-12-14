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
```powershell
uv venv
uv pip install -r .\requirements.txt
```


## Lancer
```powershell
uv run python main.py
```

La sortie est un fichier `synthese.csv` à la racine du projet, qui contient pour chaque niveau d'établissement, l'IPS moyen, médian, minimum et maximum comme ci-dessous :

|    | niveau   |   etablissements |   ips_moyen |   ips_median |   ips_min |   ips_max |
|---:|:---------|-----------------:|------------:|-------------:|----------:|----------:|
|  0 | collèges |              173 |       110.8 |        110.5 |      69.1 |     154.1 |
|  1 | lycées   |              115 |       112.1 |        114.7 |      69.6 |     153.3 |

## Résultats

Pour les établissements du Rhône, l'IPS moyen des lycées (**112,1**) est légèrement plus elevé que celui des collèges (**110,8**).