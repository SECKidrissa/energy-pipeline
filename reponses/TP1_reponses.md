# TP1 — Réponses

## Étape 1
1. Erreur : `No module named 'seaborn'`. Correction : supprimer `import seaborn` (inutilisé).
2. Chemin absolu Windows (`C:\Users\etudiant\...`) qui n'existe que sur le PC de l'auteur. Remplacé par `../data/frozen/...`.
3. Relation en U : minimum vers 16–21 °C, forte hausse par temps froid (chauffage), hausse plus faible par temps chaud (climatisation).
4. La consommation est divisée par 1 000 deux fois : valeurs 1 000× trop petites, aucun jour au-dessus de 5,2. Cause : la cellule modifie `final` sur place.

## Q1. Obstacles
1. Chemins absolus Windows
2. Pas de liste de dépendances (seaborn manquant)
3. Pas de versions des packages
4. Cellules à exécuter dans l'ordre (état caché)
5. Cellule non idempotente (÷1000)
6. Seuils codés en dur (500, 15000, -25, 50, 5,2)
7. Noms flous (`df2`, `final_final2.csv`)
8. Warnings masqués
9. Doublons supprimés arbitrairement
10. Aucun test, aucune documentation

## Q2
`ModuleNotFoundError: No module named 'seaborn'` : impossible de savoir quels packages et quelles versions installer.

## Q3
1. `/` utilise le bon séparateur selon l'OS (`\` ou `/`).
2. `Path` gère les chemins absolus et les doubles séparateurs ; `Path + str` lève une `TypeError`.

## Q4
Doublons : 2025-03-30 et 2026-03-29 à 01:00 et 01:30 UTC (passage à l'heure d'été).
Cas : une valeur « temps réel » publiée puis corrigée en « consolidée ». Si la ligne temps réel est en premier, `drop_duplicates` garde la valeur provisoire : c'est la version du notebook qui est fausse.

## Q5
Supprime le problème de la cellule « ne pas relancer 2 fois » : l'entrée n'est jamais modifiée, le résultat est le même à chaque exécution.

## `validate="one_to_one"`
Lève une erreur si un timestamp est en double d'un côté : évite la multiplication silencieuse des lignes.

## Exercice D
En heure locale, le jour du changement d'heure a 23 h (ou 25 h), avec des heures manquantes ou en double. En UTC, chaque jour a 24 h et chaque horodatage est unique.
