# Suivi des absences

Application web simple pour suivre les absences.
Tout tient dans un seul fichier : `index.html` (HTML, CSS et JavaScript, sans installation).

## Utilisation

- En ligne : ouvrir la page GitHub Pages du projet.
- En local : ouvrir `index.html` dans un navigateur.

## Fonctions

- **Appel fait** : un bouton par classe et par jour. Un jour avec au moins une saisie compte comme fait. Les jours sans appel ne comptent pas dans le taux.
- **Motif** des absences justifiées : Maladie, Raison familiale, Démarche administrative, Transport ou texte libre. Visible dans le Récap et l'export Excel.
- **Récap par période** : toute la période, un mois ou une semaine. Le statut « À surveiller » / « Critique » reste calculé sur toute la période.
- **Taux avec contexte** : par exemple « 66,7 % – 2 j sur 3 ».
- **Vue jour** pour téléphone (par défaut sous 700 px), avec de grands boutons Présent / Absent / Retard.
- **Recherche** d'un apprenant dans toutes les classes, sans tenir compte des accents.
- **Tri du Récap** : cliquer sur un titre de colonne (absences, retards, heures…) pour trier les apprenants.
- **Annuler** une saisie : bouton « ↶ Annuler » toujours visible en haut (grisé s'il n'y a rien à annuler), bouton « Annuler » dans le message après chaque modification, ou **Ctrl+Z** pour revenir plusieurs étapes en arrière (jusqu'au rechargement de la page).
- Après **F5**, la page reste au même endroit (onglet, classe, semaine ou jour, filtres, défilement).

## Données partagées

- Les données (listes et absences) sont dans un dépôt GitHub **privé** : `abs-pre-data`.
- Pour y accéder, chaque utilisateur entre le **mot de passe commun** au premier lancement.
- Chaque modification est envoyée automatiquement. Les mises à jour des autres utilisateurs arrivent toutes les 30 secondes.
- En cas de modification en même temps sur la même case, la dernière enregistrée gagne.
- Ce dépôt public ne contient aucune donnée. Les fichiers `.json`, `.csv`, `.xlsx` et `.xls` sont exclus par `.gitignore`.
