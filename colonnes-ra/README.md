# Colonnes de tri en réalité augmentée

Page web qui affiche des colonnes de tri, enterrées ou aériennes, à taille réelle sur un téléphone.

## Mettre la page en ligne

1. Créer un dépôt sur GitHub, par exemple `colonnes-ra`.
2. Y déposer tout le contenu de ce dossier (**Add file > Upload files**), en gardant les sous-dossiers `modeles` et `sites`.
3. Ouvrir **Settings > Pages**, choisir la branche `main` et le dossier `/ (root)`, puis enregistrer.
4. Attendre une ou deux minutes. La page est à l'adresse `https://VOTRE-COMPTE.github.io/colonnes-ra/`.

La page ne marche pas en double-cliquant sur `index.html` : il faut une adresse en https.

## Ajouter un site

1. Dans l'outil d'implantation, préparer le site, puis rubrique **Réalité augmentée** : donner un nom et cliquer sur **Exporter**.
2. Déposer le fichier `.glb` obtenu dans le dossier `sites`.
3. L'ouvrir avec `?site=` suivi du nom du fichier, sans `.glb`. Exemple : `https://VOTRE-COMPTE.github.io/colonnes-ra/?site=exemple-de-site`

Sur ordinateur, la page affiche le QR code correspondant, à télécharger pour un dossier.

## Contenu

- `index.html` : la page
- `model-viewer.min.js` : affichage 3D et réalité augmentée (Google, licence Apache 2.0)
- `modeles/` : les colonnes de base
- `sites/` : les implantations exportées
