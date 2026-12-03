# Kish-mish Learn (prototype)

Application web pour téléphone, prévue sur **learn.kish-mish.fr**.
On l'ouvre avec un simple lien, et on peut l'ajouter à l'écran d'accueil.
Public : 5 à 20 ans, débutants complets.

## Ce que fait cette version
- À l'arrivée, on choisit la matière : **Arabe**, **Tchétchène (Noxchi)** ou **Maths**.
- Langue de l'application : français, russe ou tchétchène (boutons FR / RU / CE en haut).
- Profil très simple : prénom, animal, code de 4 chiffres.
- Chaque matière a un chemin de 3 leçons d'essai et un « Grand défi » final.
- Façon jeu : étoiles (1 à 3) par leçon, pièces gagnées, jeu des paires, animations.
- État de chaque leçon : gris = à faire, cercle jaune = en cours avec %, pièce dorée + étoiles = terminée.

## Ajouter des sons
Mettre des fichiers MP3 dans un dossier `sons/` à côté de `index.html` :
- `sons/ar/alif.mp3`, `sons/ar/ba.mp3`, `ta`, `tha`, `jim`, `ha`, `kha`, `dal`, `dhal`, `ra`, `zay`
- `sons/ce/palochka.mp3`, `hh`, `kkh`, `gh`, `n1` à `n5`, `nana`, `da`, `vasha`, `yisha`

Sans fichier, l'arabe utilise la voix du téléphone.

## Limites connues
- La progression est gardée sur l'appareil, dans le navigateur (pas encore d'un téléphone à l'autre).
- Les textes en tchétchène sont à faire relire par un locuteur natif.
- Les contenus sont des exemples, à remplacer par le vrai programme.

## Les fichiers
- `index.html` : toute l'application (les contenus sont en haut du code, partie « CONTENUS »).
- `manifest.webmanifest` + `icon.svg` : nom et icône sur l'écran d'accueil.
- `sw.js` : permet de rouvrir l'appli sans connexion.
