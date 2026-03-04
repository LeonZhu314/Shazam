Projet de Reconnaissance et Recommandation Musicale

Ce projet se divise en deux volets principaux : l'identification de morceaux audio via un algorithme de type "Shazam" (basé sur le hachage de spectrogrammes) et un système de recommandation de chansons basé sur la similarité de caractéristiques audio.

1. Identification Musicale (Shazam-like)

Le fichier HashingSimilarity.ipynb et le script utils_projet.py contiennent l'implémentation de l'algorithme d'identification.

Fonctionnement :
Analyse Spectrale : Calcul du spectrogramme d'un signal audio via la Transformée de Fourier à Court Terme (STFT).

Extraction de Points de Constellation : Détection des maxima locaux dans le spectrogramme pour créer une "empreinte digitale" unique du morceau.

Hachage et Indexation : Les paires de points (fréquence/temps) sont transformées en hashes pour permettre une recherche rapide dans une base de données.

Recherche de Similarité : Une fonction compare les hashes d'un extrait audio inconnu avec ceux de la base de données et calcule un score de similarité basé sur les offsets temporels.

[Image d'un spectrogramme audio avec points d'intérêt pour reconnaissance de type Shazam]

2. Système de Recommandation

Le fichier Recommend.ipynb implémente un moteur de recommandation de musique.

Fonctionnement :
Vecteurs de Caractéristiques : Utilisation de caractéristiques audio (features) pour représenter chaque morceau.

Calcul de Distance : Le système calcule la distance euclidienne entre le profil de l'utilisateur (basé sur ses chansons favorites ou son expérience) et les morceaux disponibles dans le jeu de données.

Recommandations Personnalisées : La fonction recommend_songs_distance_experience2 génère une liste de morceaux suggérés en triant les distances les plus courtes.

Structure du Projet
utils_projet.py : Contient les fonctions utilitaires pour le filtrage des maxima et la recherche de morceaux.

HashingSimilarity.ipynb : Notebook de démonstration pour le processus d'identification audio.

Recommend.ipynb : Notebook dédié à l'analyse des données et à la génération de recommandations.

Prérequis
Les bibliothèques Python suivantes sont nécessaires :

librosa (traitement audio)

numpy (calcul numérique)

matplotlib (visualisation)

numba (accélération des calculs)

scikit-learn (calcul des distances euclidiennes)
