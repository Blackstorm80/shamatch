# Tâches d'Imen — SHAMATCH

Rendu final du projet : **lundi 4 janvier 2027, 23h59** (code `shamatch.ipynb` + rapport + jeu de données).
César intègre tes fonctions dans `shamatch.ipynb` : il lui faut tes parties **avant** la date limite.

| # | Tâche | Livrable | Date cible |
|---|---|---|---|
| 1 | Corpus « photos de presse » | dossier `dataset/presse/` + lignes dans `sources.csv` | 27/12 |
| 2 | Index des descripteurs | fonctions `construire_index()` et `chercher()` | 28/12 |
| 3 | Vérification géométrique RANSAC | fonction `verifier_ransac()` | 28/12 |
| 4 | Requêtes dégradées | dossier `dataset/requetes_degradees/` + fonction `degrader()` | 30/12 |
| 5 | Consignes d'utilisation | `README.md` | 02/01 |

> Les dates sont des propositions : on les ajuste ensemble, mais les tâches 2 et 3 doivent arriver tôt, car le moteur en dépend.

---

## Règle de travail avec git

- **Ne modifie jamais `shamatch.ipynb` directement** : deux personnes sur le même notebook = conflits git presque impossibles à résoudre.
- Travaille dans **ton propre notebook**, `travail_imen.ipynb`, à la racine du dépôt.
- Quand une fonction est finie et testée : commit, push, et préviens César. Il la recopie dans `shamatch.ipynb`.
- Avant de commencer à travailler : `git pull`.

---

## 1. Corpus « photos de presse »

Le rapport promet un second corpus : *« les logos contiennent peu de détails et les photographies beaucoup »*. Il sert à comparer les performances du moteur sur les deux types d'images.

- Des **photographies** où le logo d'une de nos 14 marques apparaît dans une vraie scène : façade, enseigne, véhicule, emballage, affiche.
- Les photos q6 à q10 (siège PayPal, boîte aux lettres La Poste, tour BNP…) en sont le début : elles peuvent être déplacées ou dupliquées ici.
- **Contrainte de l'énoncé** : une imagette de requête ne doit jamais être découpée dans une image de la collection.
- Pour chaque image : une ligne dans `dataset/sources.csv` avec **l'origine** (URL ou « photo personnelle ») et la licence si elle est connue. La consigne demande de citer les sources.
- Nommage : `marque_description.ext`, **sans `_` dans le nom de la marque** (ex. `laposte_boite-aux-lettres.jpg`), car le programme lit la marque dans le nom du fichier.
- Dans `sources.csv`, la colonne `source` de q6 à q10 vaut encore « à compléter (origine de l'image) » : à remplir.

## 2. Index des descripteurs

Le rapport promet *« une indexation pour accélérer la recherche »*. Sans index, chaque requête est comparée une par une aux 28 références.

Contrat à respecter (César appelle ces fonctions, il ne faut pas changer leur forme sans le prévenir) :

```python
def construire_index(descripteurs_refs, algo):
    """descripteurs_refs : liste de tableaux NumPy, un par image de référence
    algo : "sift" (descripteurs réels) ou "orb" (descripteurs binaires)
    renvoie : un objet index, réutilisable pour toutes les requêtes"""

def chercher(index, descripteurs_requete, k=2):
    """renvoie, pour chaque descripteur de la requête, ses k plus proches voisins
    (avec le numéro de l'image de référence d'où vient chaque voisin)"""
```

Points à traiter et à expliquer dans le rapport :
- SIFT et ORB n'utilisent pas la même distance (euclidienne pour SIFT, Hamming pour ORB) : l'index doit en tenir compte.
- Mesurer le temps d'une recherche **avec** et **sans** index : c'est la preuve que l'index sert à quelque chose.

## 3. Vérification géométrique RANSAC

Le rapport promet *« une vérification géométrique par RANSAC qui écarte les correspondances incohérentes »*. Le score de SHAMATCH = le nombre de correspondances qui passent ce filtre.

```python
def verifier_ransac(kp_requete, kp_ref, paires):
    """kp_requete, kp_ref : points clés des deux images
    paires : correspondances déjà filtrées par le ratio de Lowe
    renvoie : (nb_inliers, H)
      nb_inliers : nombre de paires cohérentes avec une même homographie
      H : la matrice d'homographie 3x3, ou None s'il y a moins de 4 paires"""
```

- Moins de 4 paires : impossible d'estimer une homographie → renvoyer `(0, None)`, sans planter.
- Bonus utile à l'interface : une fonction qui dessine le cadre de l'imagette sur l'image de référence à partir de `H`.
- Le rapport doit **expliquer** le principe de RANSAC et citer sa source (Fischler et Bolles, 1981).

## 4. Requêtes dégradées

Le rapport promet de dégrader les requêtes *« de façon contrôlée : rotation, changement d'échelle, flou, compression, découpe »*.

```python
def degrader(image, type_degradation, niveau):
    """type_degradation : "rotation", "echelle", "flou", "compression" ou "decoupe"
    niveau : l'intensité (ex. angle en degrés, facteur d'échelle, taille du noyau de flou,
             qualité JPEG, pourcentage découpé)
    renvoie : l'image dégradée"""
```

- Générer, pour chaque requête q1 à q10, plusieurs niveaux de chaque dégradation dans `dataset/requetes_degradees/`.
- Nommage qui dit tout : `q3_rotation_30.png`, `q3_flou_7.png`, `q3_compression_20.jpg`…
- Ces images servent à tracer les courbes « taux de réussite en fonction du niveau de dégradation » de la partie 3 du rapport.

## 5. README.md

Critère d'évaluation : *« il doit être facile d'utiliser le programme et les consignes doivent être simples »*.

- Ce que fait SHAMATCH, en 2 phrases.
- Installation : `python -m pip install -r requirements.txt`.
- Lancement : `python -m notebook`, ouvrir `shamatch.ipynb`, exécuter toutes les cellules.
- Utilisation du panneau : choisir une imagette, un jeu de données, un algorithme, saisir le domaine, cliquer sur « Analyser ».
- Comment lire le résultat : les trois verdicts (domaine officiel / usurpation probable / marque inconnue) et le score.
- La cellule de secours si les widgets ne s'affichent pas.
- Contenu de `dataset/` et ajout d'une nouvelle marque (images + ligne dans `domaines_officiels.csv`).

> Le README se finalise en dernier, quand l'interface de César est stable.

---

## À savoir avant un éventuel oral

L'énoncé demande un projet développé **en binôme**. Chacun doit pouvoir expliquer le principe de tout le moteur (SIFT/ORB, ratio de Lowe, index, RANSAC, score), pas seulement sa partie.
