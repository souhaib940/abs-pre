# Suivi des absences

Application web simple pour suivre les absences.
Tout tient dans un seul fichier : `index.html` (HTML, CSS et JavaScript, sans installation).

## Utilisation

- En ligne : ouvrir la page GitHub Pages du projet.
- En local : ouvrir `index.html` dans un navigateur.

## Données partagées

- Les données (listes et absences) sont dans un dépôt GitHub **privé** : `abs-pre-data`.
- Pour y accéder, chaque utilisateur entre le **mot de passe commun** au premier lancement.
- Chaque modification est envoyée automatiquement. Les mises à jour des autres utilisateurs arrivent toutes les 30 secondes.
- En cas de modification en même temps sur la même case, la dernière enregistrée gagne.
- Ce dépôt public ne contient aucune donnée. Les fichiers `.json`, `.csv`, `.xlsx` et `.xls` sont exclus par `.gitignore`.
