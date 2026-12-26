# Mon Prog Foot

Programme des matchs de foot à la télé, avec équipes favorites. L'appli lit le programme sur footao.tv à chaque ouverture.

## Installer sur Android

1. Ouvre la page **Releases** du dépôt sur ton téléphone (lien « Releases » à droite de la page du dépôt).
2. Télécharge `MonProgFoot.apk` de la dernière version.
3. Ouvre le fichier. Android demande d'autoriser l'installation depuis Chrome : accepte, puis Installer.

Les nouvelles versions s'installent par-dessus l'ancienne, favoris conservés.

## Ouvrir une chaîne dans Loopix TV

Touche le bouton ▶ d'une chaîne : son nom est copié et Loopix TV (`com.looman.iptv`) s'ouvre. Il reste à coller le nom dans la recherche de Loopix.

## Compiler

Chaque push sur `main` lance le workflow GitHub Actions « Compiler l'APK », qui publie l'APK dans une nouvelle release.
