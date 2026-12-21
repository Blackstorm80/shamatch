# Convention de collaboration — SHAMATCH

## La règle

**Personne ne travaille directement sur `main`.** `main` contient uniquement du travail relu et fonctionnel.
Chaque tâche se fait sur **sa propre branche**, puis arrive sur `main` par une **pull request** relue par l'autre membre du binôme.

## Nommage des branches

`prenom/sujet-court`, en minuscules, avec des tirets :

| Exemple | Pour |
|---|---|
| `cesar/section-1-reglages` | section 1 du notebook |
| `cesar/moteur-appariement` | extraction SIFT/ORB et ratio de Lowe |
| `imen/corpus-presse` | photos de presse |
| `imen/index` | index des descripteurs |
| `imen/ransac` | vérification géométrique |
| `imen/degradations` | requêtes dégradées |
| `imen/readme` | consignes d'utilisation |

Une branche = une tâche. Une fois fusionnée, on la supprime.

## Qui modifie quel fichier

- `shamatch.ipynb` : **seulement sur les branches de César** (deux personnes sur le même notebook = conflits presque impossibles à résoudre).
- `travail_imen.ipynb` : le notebook de développement d'Imen. César y reprend les fonctions finies pour les intégrer dans `shamatch.ipynb`.
- `dataset/` : chacun ajoute des fichiers dans **son** sous-dossier, sans renommer ni supprimer ceux de l'autre.

## Le cycle d'une tâche (PowerShell)

1. Partir de la dernière version de `main` :
   ```powershell
   git switch main
   git pull
   git switch -c imen/ransac
   ```
2. Travailler, puis enregistrer régulièrement :
   ```powershell
   git add travail_imen.ipynb
   git commit -m "RANSAC : verifier_ransac() et cas < 4 paires"
   ```
3. Envoyer la branche sur GitHub :
   ```powershell
   git push -u origin imen/ransac
   ```
4. Ouvrir la **pull request** vers `main` (sur github.com, ou `gh pr create`), décrire ce qui est fait et comment le tester.
5. L'autre membre **relit**, teste, commente. Une fois validée : **fusion** dans `main`, puis suppression de la branche.
6. Avant toute nouvelle tâche : revenir à l'étape 1.

## Messages de commit

Une ligne qui dit **ce qui change**, au présent : `Index : construire_index() pour SIFT et ORB`.
Pas de « modif », « update », « test ».
