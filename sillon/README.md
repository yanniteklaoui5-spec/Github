# Sillon

Un lecteur de musique qui tourne dans ton navigateur, sur ton PC, gratuitement. Il lit tes propres fichiers audio. Rien n'est envoyé en ligne et il n'y a pas de compte à créer.

Il ne remplace pas le catalogue d'un service de streaming : il lit la musique que tu as déjà (MP3, FLAC, OGG, WAV, M4A selon le navigateur).

## Lancer

Ouvre `index.html` dans Chrome, Edge ou Firefox (double-clic sur le fichier). Pas d'installation.

Au premier lancement, 5 morceaux de démo générés par le navigateur sont là pour essayer l'appli. Le lien « Masquer » dans la colonne de gauche les cache.

## Ce qu'il fait

- Import de fichiers ou d'un dossier entier, par bouton ou par glisser-déposer.
- Lecture des tags (titre, artiste, album, numéro de piste, année) et de la pochette intégrée, pour les MP3 (ID3 v2.2 à v2.4) et les FLAC. Sans tag, le nom du fichier sert : `03 - Artiste - Titre.mp3`.
- Vues Titres, Albums, Artistes, Favoris et Playlists, avec recherche et tri.
- Playlists : créer, renommer, supprimer, ajouter ou retirer un titre. Une suppression peut être annulée pendant 6 secondes.
- File d'attente (« Lire juste après », « Ajouter à la file »), lecture aléatoire, répétition de la liste ou du titre.
- Égaliseur trois bandes avec préréglages.
- Commandes multimédia du système (touches du clavier, écran de verrouillage).
- Raccourcis : `Espace` lecture/pause, `←` `→` reculer ou avancer de 5 s, `Maj` + `→` titre suivant, `Maj` + `←` précédent, `M` couper le son, `L` favori, `/` recherche.

## Où sont mes données

Les fichiers importés, les playlists et les réglages sont gardés dans le navigateur (IndexedDB et localStorage) sur cet ordinateur. Vider les données du site efface la bibliothèque, pas tes fichiers d'origine. Un autre navigateur ou un autre ordinateur repart d'une bibliothèque vide.
