# Projet IPS
Retourne une ligne par niveau : avec des indicateurs commun (nb etab, ips_moyen, ips_min, ips_max)

## Mes données
Deux fichiers : ips-colleges-rhone.csv et ips-lycees-rhone.csv
Ce qu'elles représentent : l'indice social
La source : (DEPP, data.education.gouv.fr)
La licence :(Licence Ouverte 2.0)

Il faut les copier dans le dossier data

## Installer
Dans VS Code > File > Open Folder > projet_ips
Puis toujours dans VS Code, aller dans : View > Terminal 
copier coller dedans ce qui suit :
uv venv
uv pip install -r requirements.txt

## Lancer
uv run python main.py

Niveaux : 2
     niveau  etablissements  ips_moyen  ips_median  ips_min  ips_max
0  collèges             173      110.8       110.5     69.1    154.1
1    lycées             115      112.1       114.7     69.6    153.3

## Résultats
**Niveaux : 2**

| Niveau   | Établissements | IPS moyen | IPS médian | IPS min | IPS max |
|----------|---------------:|----------:|-----------:|--------:|--------:|
| Collèges |            173 |     110.8 |      110.5 |    69.1 |   154.1 |
| Lycées   |            115 |     112.1 |      114.7 |    69.6 |   153.3 |

Il y a plus de collèges que de lycées. Ajout de la colonne IPS median.