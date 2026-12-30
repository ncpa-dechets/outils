# Colonnes de tri en réalité augmentée

Page web qui affiche des colonnes de tri, enterrées ou aériennes, à taille réelle sur un téléphone.

## Adresse

La page fait partie du dépôt `outils` : https://ncpa-dechets.github.io/outils/colonnes-ra/

Elle ne marche pas en double-cliquant sur `index.html` : il faut une adresse en https.

## Ajouter un site

1. Dans l'outil [Implantation 3D de colonnes](https://ncpa-dechets.github.io/outils/rendu3d-colonnes.html), préparer le site, puis rubrique **Réalité augmentée** : donner un nom et cliquer sur **Exporter (.glb)**.
2. Déposer le fichier `.glb` obtenu dans le dossier `sites`, sans changer son nom ([déposer un fichier](https://github.com/ncpa-dechets/outils/upload/main/colonnes-ra/sites)).
3. Attendre une ou deux minutes, puis ouvrir la page avec `?site=` suivi du nom du fichier, sans `.glb`. Exemple : https://ncpa-dechets.github.io/outils/colonnes-ra/?site=exemple-de-site

Sur ordinateur, la page affiche le QR code correspondant, à télécharger pour un dossier.

Les fichiers déposés sont publics. Pour ne pas y joindre l'emplacement, décocher **Joindre l'emplacement posé sur la carte** avant d'exporter.

## Contenu

- `index.html` : la page
- `model-viewer.min.js` : affichage 3D et réalité augmentée (Google, licence Apache 2.0)
- `modeles/` : les colonnes de base
- `sites/` : les implantations exportées
