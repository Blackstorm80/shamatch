# SHAMATCH

Projet d'Informatique graphique et vision, L3, 2026-2027.
Binôme : AMOUGOU Clément et ARJOUN Imen, groupe de TD 01.

SHAMATCH reconnaît la marque d'un logo dans une image. Il regarde ensuite si le nom de domaine appartient bien à cette marque, pour repérer les faux sites.

## Installation

Il faut avoir Python 3. Ouvrir un terminal dans le dossier du projet et taper :

```
python -m pip install -r requirements.txt
```

## Lancer le programme

1. Taper `python -m notebook` dans le terminal.
2. Ouvrir `shamatch.ipynb`.
3. Exécuter toutes les cellules (menu Run > Run All Cells).

## Utiliser le programme

1. Choisir une image.
2. Choisir un jeu de données.
3. Choisir un algorithme : SIFT ou ORB.
4. Écrire le nom de domaine, par exemple `paypal.com`.
5. Cliquer sur « Analyser ».

Si le panneau ne s'affiche pas, utiliser la cellule de secours de `shamatch.ipynb`.

## Comprendre le résultat

- **Domaine officiel** : la marque est reconnue et le domaine est dans notre liste.
- **Usurpation probable** : la marque est reconnue, mais le domaine n'est pas dans notre liste.
- **Marque inconnue** : le programme n'a pas reconnu de marque.

Le **score** est le nombre de points communs entre l'image et le logo. Plus il est grand, plus le résultat est sûr.

Attention : SHAMATCH peut signaler un faux site, mais il ne prouve jamais qu'un site est sûr.

## Le dossier `dataset`

- `references/` : captures des sites officiels (14 marques)
- `logos/` : logos découpés dans ces captures
- `requetes/` : images de test (q1 à q10)
- `requetes_degradees/` : les mêmes images, abîmées (rotation, flou, etc.)
- `presse/` : photos où on voit un logo
- `domaines_officiels.csv` : domaines officiels de chaque marque
- `sources.csv` : origine des images

## Ajouter une marque

1. Mettre une image du logo dans `dataset/logos/`, avec un nom comme `fnac_logo.png`. Il ne faut pas de `_` dans le nom de la marque.
2. Ajouter le domaine de la marque dans `domaines_officiels.csv`.
3. Ajouter l'origine de l'image dans `sources.csv`.
4. Relancer toutes les cellules.
