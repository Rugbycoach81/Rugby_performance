# Rugby Performance — version initiale

## Ce que contient cette version
- Gestion de l'effectif (ajout/modification/suppression des joueurs).
- Saisie des évaluations par match, joueur, poste, temps de jeu et statut.
- Notes par familles de postes, classements, moyenne de saison et cinq dernières évaluations.
- Export CSV, sauvegarde JSON et impression PDF.
- Stockage local sur l'appareil et mode application installable (PWA).

## Important
Cette version stocke les données dans le navigateur de l'appareil. Elle ne synchronise pas encore automatiquement l'iPhone et l'ordinateur. Utiliser l'export/import de sauvegarde pour transférer les données. La synchronisation cloud sera ajoutée dans une prochaine étape.

Les pondérations sont des réglages initiaux, à valider avec le staff. Les scores affichent un niveau de fiabilité. Les franchissements et plaquages subis sont conservés comme contexte et ne donnent pas de points automatiques. Les poids sont normalisés sur les domaines disponibles. Les règles de discipline et les seuils de fiabilité devront être calibrés avec les analyses vidéo réelles.

## Installation sur iPhone
1. Publier le contenu de ce dossier sur un hébergement HTTPS (par exemple GitHub Pages).
2. Ouvrir l'adresse publiée dans Safari sur l'iPhone.
3. Appuyer sur Partager, puis « Sur l'écran d'accueil », puis Ajouter.
4. Lancer Rugby Performance depuis la nouvelle icône.

## Fichiers
- index.html : application.
- manifest.webmanifest : paramètres d'installation.
- sw.js : cache hors ligne.
