# WD TV Scraper

**WD TV Scraper** est une application de bureau personnelle pour **Windows 11** destinée à préparer les métadonnées de films et séries pour le lecteur multimédia **WD TV Live Streaming**.

> **Statut : prototype.** Le fonctionnement avec l’API TMDB et la compatibilité avec un lecteur physique WD TV Live Streaming n’ont pas encore été validés de bout en bout.

## Fonctionnalités

- Recherche de films et séries dans **The Movie Database (TMDB)**.
- Récupération des titres et résumés en **français**, lorsqu’ils sont disponibles.
- Génération de fichiers de métadonnées **XML** à côté des vidéos.
- Téléchargement d’illustrations aux formats `.jpg` et `.metathumb`.
- Reconnaissance des épisodes nommés `S01E02` ou `1x02`.
- Analyse des sous-dossiers et possibilité de conserver les XML existants.
- Interface graphique simple, utilisable sur Windows 11.

## Exemple de fichiers

Pour une vidéo `Mon Film.mkv`, le programme peut créer :

- `Mon Film.xml` : titre, synopsis, année, genres et distribution.
- `Mon Film.metathumb` : vignette destinée au lecteur WD TV.
- `Mon Film.jpg` : copie de l’image.

Les fichiers vidéo originaux ne sont pas modifiés.

## Installation sur Windows 11

1. Installer **Python 3** depuis [python.org](https://www.python.org/downloads/windows/).
2. Télécharger les fichiers du projet sur votre ordinateur.
3. Lancer `demarrer_windows.bat` pour ouvrir l’application.
4. Pour construire un exécutable Windows autonome, lancer `construire_exe_windows11.bat`. Le programme généré se trouve dans `dist/WD_TV_Scraper.exe`.

La création de l’exécutable nécessite temporairement Python et une connexion Internet. L’exécutable n’a pas été compilé ni testé sur Windows dans cet environnement.

## Configuration de TMDB

1. Créer un compte sur [TMDB](https://www.themoviedb.org/).
2. Demander des identifiants API depuis les paramètres du compte.
3. Copier le **jeton d’accès en lecture à l’API** dans le champ prévu par l’application.
4. Sélectionner un dossier de vidéos et lancer l’analyse.

**Ne publiez jamais votre jeton API dans ce dépôt GitHub.**

## Limites connues

- Le premier résultat de recherche TMDB est sélectionné automatiquement. Vérifiez les correspondances avant d’utiliser les métadonnées.
- Les épisodes doivent avoir un nom reconnaissable, par exemple `Ma Serie S01E02.mkv`.
- Une connexion Internet est nécessaire pour récupérer les données et images.
- La compatibilité des fichiers XML et `.metathumb` dépend du firmware du WD TV Live Streaming.
- Les séries sont recherchées sur TMDB, pas sur TheTVDB.

## Utilisation prévue

Projet personnel, privé et non commercial, pour organiser une vidéothèque locale compatible avec WD TV Live Streaming.

## Attribution

This product uses the TMDB API but is not endorsed or certified by TMDB.

Les données et images proviennent de [The Movie Database (TMDB)](https://www.themoviedb.org/), sous réserve de ses conditions d’utilisation.

## Sources techniques

- [Documentation de l’API TMDB](https://developer.themoviedb.org/reference/getting-started)
- [Exemple de métadonnées WD TV sur la communauté Western Digital](https://community.wd.com/t/some-movies-are-missing-thumbnails/238721)
