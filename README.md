# Tiakola – Titres, featurings et dates

Page avec défilement des titres, artistes et dates, photos en fond et mix audio.

## Publier sur GitHub Pages

1. Sur https://github.com, clique sur **New repository**, donne un nom (ex. `tiakola`),
   laisse **Public**, puis **Create repository**.
2. Clique sur **uploading an existing file** et glisse **tout le contenu** du dossier
   décompressé : `index.html`, le dossier `assets`, `.nojekyll`, `README.md`.
   Puis **Commit changes**.
3. Va dans **Settings > Pages**, choisis **Deploy from a branch**, branche **main**,
   dossier **/ (root)**, puis **Save**.
4. Après 1 à 2 minutes, ton lien sera : `https://TON-PSEUDO.github.io/NOM-DU-DEPOT/`

## Modifier
- Titres, artistes, dates : liste `D` dans la balise `<script>` de `index.html`.
- Photos : remplace les fichiers `assets/photo1.jpg` à `photo5.jpg`.
- Musique : remplace `assets/mix.mp3` (durée du mix : constante `MIX_SECONDS`).
