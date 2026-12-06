# Kish-mish Learn (appli élève, version 3)

Application web pour téléphone, en ligne sur **learn.kish-mish.fr**.
On l'ouvre avec un simple lien, et on peut l'ajouter à l'écran d'accueil.
Public : 5 à 20 ans, débutants complets.

## Ce que fait cette version (V3)
- Couleurs (règle 60-30-10) : fond gris clair, cartes blanches, un seul bleu (#1877f2) pour les boutons d'action ; vert/rouge pour juste/faux, jaune pour les pièces. Police du téléphone. Mode sombre/clair. Les leçons sont une liste de cartes numérotées.
- Pensé pour les enfants : inscription en 4 petites étapes (animal, nom, mot de passe, e-mail d'un parent « pas obligatoire » avec un bouton « Passer »), gros boutons qui s'enfoncent quand on appuie, un double appui ne compte qu'une fois, question en gros, et le son de chaque lettre en gros dans la carte (ex. « se lit z »).
- Tout en haut : mode sombre / clair, **Se connecter**, langue (FR / RU / NOX), pièces d'or (on touche pour l'explication).
- Tout en bas : **Ma progression**, **Écrire à l'assistance**, **Je participe au projet** (https://kish-mish.fr/contact/).
- Matières : **Arabe**, **Noxchi**, **Maths**.
- **Mot de passe oublié** : l'élève écrit son nom ou son e-mail, reçoit un lien par e-mail (valable 1 heure) et choisit un nouveau mot de passe. Sans e-mail, l'admin peut redonner un mot de passe.
- **Arabe et Noxchi** : Leçon 1 = l'alphabet dans l'ordre, puis mélangé. Leçon 2 = lire 2 lettres, puis 3, puis des mots.
- **Maths** : l'élève choisit son niveau (13 niveaux, de 5 à 14 ans) : nombres jusqu'à 10, additions, soustractions, nombres jusqu'à 100, tables, divisions, fractions, nombres à virgule, nombres négatifs, priorités, équations, puissances. Les questions sont fabriquées par l'appli, elles changent à chaque fois.
- Dans chaque matière, deux onglets simples : **📚 Leçons** et **🎮 Jeux**.
- **La course** (mini-jeu) : l'animal de l'élève court, un obstacle arrive puis s'arrête ; la question s'affiche en gros dans une bulle au-dessus de l'obstacle, et la course attend la réponse (pas de chrono). Bonne réponse = saut, erreur = un cœur en moins (3 cœurs). Les questions viennent des leçons déjà commencées.
- Pièces d'or : +10 par bonne réponse, −5 par erreur (jamais en dessous de 0).
- **Noxchi gratuit, sur demande** : sur l'accueil, la carte Noxchi a un gros cadenas transparent et l'étiquette « 🎁 Gratuit · demande l'accès ». L'écran de demande explique en 3 étapes : envoie ta demande, on t'envoie un code, tape le code. Tant que le code n'est pas validé, Noxchi n'apparaît pas dans « Ma progression ».

## Ajouter des sons
Mettre des fichiers MP3 dans `sons/ar/`, `sons/ce/` ou `sons/ma/` (ou les envoyer depuis l'espace admin).
Le nom du fichier = le code de la carte, par exemple :
- Arabe : `alif.mp3`, `ba.mp3`, `ta.mp3` … ; syllabes `r_ba.mp3`, `r_bu.mp3` … ; mots `w_bab.mp3`, `w_nar.mp3` …
- Tchétchène : lettres `ce_a.mp3`, `ce_b.mp3`, `ce_palochka.mp3` … ; syllabes `c_ma.mp3` … ; nombres `n1.mp3` à `n5.mp3`.
La liste complète des codes est dans `contenu/cours-v2.json`. Sans fichier, l'arabe utilise la voix du téléphone.

## Contenu des cours
- `contenu/cours-v2.json` : le programme complet (arabe 11 leçons, noxchi 13, maths 13 niveaux). À importer dans l'espace admin avec « Remplacer ».
- `contenu/content-local.json` : le même contenu, déjà intégré dans `index.html` (utilisé si le serveur ne répond pas).

## Limites connues
- Les textes en noxchi (et les noms des niveaux de maths en noxchi) sont à faire relire par un locuteur natif.

## Les fichiers
- `index.html` : toute l'application élève.
- `manifest.webmanifest` + `icon.svg` : nom et icône sur l'écran d'accueil.
- `sw.js` : permet de rouvrir l'appli sans connexion.
- `api/` et `admin/` : le serveur et l'espace admin (voir `INSTALLER-SERVEUR.md`). Ne jamais écraser `api/config.php` en ligne.
