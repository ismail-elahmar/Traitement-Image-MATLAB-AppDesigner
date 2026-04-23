# 📸 Application Interactive de Traitement d'Images (MATLAB)

Ce projet est une application logicielle dotée d'une interface graphique (GUI) développée sous **MATLAB App Designer**. Il a été réalisé dans le cadre du programme universitaire de Master 1 (S2 ADIA) pour illustrer concrètement les algorithmes fondamentaux de la vision par ordinateur et du traitement d'images numériques.

## 🚀 Aperçu de l'Application

*(Note : Pour afficher votre image ici, uploadez l'image de votre interface sur GitHub, copiez son lien, et remplacez ce texte par : `![Aperçu de l'interface](lien_de_votre_image.jpg)` )*

## 🛠️ Fonctionnalités Implémentées

L'application agit comme un véritable tableau de bord analytique et propose les traitements suivants :

* **Analyse globale de l'image :** * Conversion automatique en niveaux de gris.
  * Extraction et affichage dynamique des statistiques spatiales (Moyenne, Écart-type, Minimum, Maximum, Entropie).
  * Affichage comparatif des histogrammes (Original vs Résultat).
* **Transformations Non Linéaires :**
  * Correction Gamma (avec choix dynamique de la valeur $\gamma$ via menu déroulant).
  * Transformation Logarithmique.
  * Transformation Exponentielle.
* **Amélioration du Contraste :**
  * Étirement linéaire (Maximisation de la plage dynamique).
  * Égalisation d'histogramme (Redistribution probabiliste).
* **Détection de Contours :**
  * Application du filtre de Sobel (calcul du gradient spatial).
* **Segmentation :**
  * Binarisation automatique par seuillage utilisant la **méthode d'Otsu** (minimisation de la variance intra-classe).

## 💻 Comment utiliser ce projet

### Option 1 : Utilisation avec MATLAB (Code Source)
1. Clonez ce dépôt ou téléchargez le code source.
2. Ouvrez MATLAB.
3. Double-cliquez sur le fichier `.mlapp` pour l'ouvrir dans App Designer.
4. Cliquez sur le bouton **Run** (Exécuter) en haut de l'écran.

### Option 2 : Utilisation sans MATLAB (Version Exécutable)
Un fichier exécutable autonome (`.exe`) a été généré pour les utilisateurs sous Windows ne possédant pas de licence MATLAB.
1. Allez dans la section **[Releases](../../releases)** à droite de cette page.
2. Téléchargez le fichier d'installation `_installer.exe`.
3. Lancez l'installation (l'installateur téléchargera automatiquement le *MATLAB Runtime* nécessaire).

## 👨‍💻 Auteur
**Ismail Elahmar** *Étudiant en Master 1 (S2 ADIA)* Projet réalisé dans le cadre de l'évaluation des compétences en traitement d'images et vision par ordinateur.