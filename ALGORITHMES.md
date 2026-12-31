# Algorithmes de SHAMATCH (langage naturel)

Écrits avant le code. Chaque algorithme est vérifié sur ses cas tests avant d'être codé.

| # | Algorithme | Section du notebook | Responsable | État |
|---|---|---|---|---|
| A1 | Le domaine est-il officiel pour cette marque ? | 1 | César | ✅ validé le 22/12 |
| A2-A3 | Extraire, apparier (ratio de Lowe) | 2 | César | 🟡 brouillon, 3 manques |
| A4 | Classer les marques, score, verdict | 2 | César | ✅ validé le 22/12 (seuil à calibrer) |
| A5 | Interface : du clic à l'affichage | 3 | César | ✅ validé le 22/12 (2 précisions ajoutées) |
| — | Index, RANSAC | 2 | Imen | voir TACHES_IMEN.md |

---

## A1 — DomaineOfficiel ✅

```
ENTRÉE  : marque (trouvée par l'image), domaine (donné par l'utilisateur),
          DOMAINES (table marque → liste de domaines officiels)
SORTIE  : VRAI si le domaine appartient à la marque, FAUX sinon

1. Mettre le domaine en minuscules.
2. Pour chaque domaine officiel d de la marque :
     si domaine = d, ou si domaine se termine par "." + d  → renvoyer VRAI
   (le point oblige la correspondance à tomber sur une frontière entre deux parties du nom)
3. Renvoyer FAUX.
```

Cas tests :

| marque | domaine | attendu | pourquoi |
|---|---|---|---|
| microsoft | `login.microsoftonline.com` | VRAI | se termine par `.microsoftonline.com` |
| amazon | `amazon.fr.securite-compte.com` | FAUX | se termine par `securite-compte.com`, aucune frontière sur `amazon.fr` |
| paypal | `paypa1.com` | FAUX | ni égal ni suffixe de `paypal.com` |
| netflix | `NETFLIX.COM` | VRAI | `netflix.com` après mise en minuscules |

## A2-A3 — ComparerRequete 🟡

```
1. Extraire les points clés de l'image, puis un descripteur par point.
2. Pour chaque descripteur de la requête, chercher les 2 plus proches dans la référence (d1, d2).
3. Garder la paire si d1 < 0,75 × d2 (ratio de Lowe : on écarte les paires ambiguës).
4. Alignement géométrique des paires restantes : RANSAC (Imen).
5. Le score = nombre de paires validées par RANSAC.
```

Manques à intégrer :
- **Étape 0** : passer en niveaux de gris ; extraire les 28 références **une seule fois** au démarrage.
- **Boucle** : répéter 2 à 4 pour chaque référence ; garder par marque le **meilleur** score (accueil ou connexion).
- **Verdict** : le score désigne la marque ; le verdict croise cette marque avec A1 → c'est A4.

## A4 — Verdict ✅

```
ENTRÉE  : scores (marque → meilleur nombre de paires validées), domaine, DOMAINES, SEUIL
SORTIE  : marque retenue, score, verdict

1. Garder la marque au plus grand score.
2. Si ce score est sous le SEUIL → verdict « marque inconnue : je ne peux pas aider ». Fin.
3. Sinon, appeler A1 avec la marque gardée et le domaine :
     A1 = VRAI → verdict « site officiel de la marque »
     A1 = FAUX → verdict « usurpation probable de la marque »
```

Cas tests (SEUIL = 15) :

| scores | domaine | verdict | commentaire |
|---|---|---|---|
| amazon 42, apple 9, paypal 6 | `amazon-livraison-colis.fr` | usurpation probable d'Amazon | A1 = FAUX : pas de frontière sur `amazon.fr` |
| orange 11, ameli 8, microsoft 4 | `orange.fr` | marque inconnue | **échec à documenter** : vrai site d'Orange, mais favicon trop pauvre en détails |

À retenir :
- « marque inconnue » n'est jamais « site sûr » : le programme refuse de conclure plutôt que de se tromper.
- Le SEUIL n'est pas choisi au hasard : il se calibre sur les données (section 4, évaluation), et il est différent pour SIFT et pour ORB.

## A5 — Interface ✅

```
AU DÉMARRAGE
1. Scanner les dossiers du dataset : garder les fichiers dont l'extension, mise en minuscules,
   est .png, .jpg, .jpeg ou .webp.
2. Remplir les menus déroulants (imagette, jeu de données, algorithme) avec ce qui a été trouvé ;
   présélectionner le premier élément de chaque menu.
3. Préparer un cache vide : (jeu, algorithme) → index. Aucun index n'est calculé à ce stade.

À CHAQUE CLIC SUR « ANALYSER »
1. Si l'adresse est vide → afficher « Collez l'adresse du site à vérifier. » Fin.
   Si le jeu choisi ne contient aucune image → afficher « Le dossier <jeu> ne contient aucune image. » Fin.
2. Nettoyer l'adresse :
     a. s'il y a un « // », retirer tout jusqu'à « // » inclus ;
     b. couper au premier caractère parmi « / », « ? », « # », « : » (chemin, paramètres, port).
3. Si (jeu, algorithme) est dans le cache → réutiliser l'index ; sinon le calculer et le ranger.
4. Lancer A2-A3 puis A4 avec l'imagette, l'index et le domaine nettoyé.
5. Afficher la marque retenue, le score, le verdict et l'image des correspondances.
```

Précisions ajoutées à la relecture : « s'il y a un // » en 2a (sinon une adresse tapée sans https:// casse),
et les étapes 4-5 (lancer le moteur, afficher), sous-entendues.

Cas tests du nettoyage :

| Adresse collée | Après 2a | Après 2b |
|---|---|---|
| `https://amazon.fr.securite-compte.com/compte/connexion?id=8841` | `amazon.fr.securite-compte.com/compte/connexion?id=8841` | `amazon.fr.securite-compte.com` |
| `www.paypal.com:443/signin` | inchangée (pas de //) | `www.paypal.com` |
| `amazon.fr` | inchangée | `amazon.fr` |

Règle de sécurité : une entrée manquante n'est **jamais** remplacée par une valeur cachée. On affiche un message
et on n'analyse pas. Seule la présélection visible des menus fait office de valeur par défaut.
