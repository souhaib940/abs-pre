# Suivi des absences

Application web simple pour suivre les absences.
Tout tient dans un seul fichier : `index.html` (HTML, CSS et JavaScript, sans installation).

## Utilisation

- En ligne : ouvrir la page GitHub Pages du projet.
- En local : ouvrir `index.html` dans un navigateur.

## Données

- `data.json` contient la liste des classes et des apprenants (nom et prénom uniquement).
  Au premier lancement, si le navigateur ne contient aucune liste, la page charge ce fichier.
  Ensuite, les absences sont enregistrées dans le navigateur, pas sur GitHub.
- ⚠️ Le dépôt est public : `data.json` est visible par tout le monde.
- Les autres fichiers de données (`.json`, `.csv`, `.xlsx`, `.xls`) ne doivent jamais être publiés.
  Ils sont exclus par le fichier `.gitignore`.
