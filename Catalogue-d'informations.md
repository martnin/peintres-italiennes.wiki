# Catalogue d'informations 
---------
Ce catalogue contient une liste de classes d'objets, ainsi que de leurs propriétés et relations.

Pour accéder à davantage au corpus, merci de visiter la page d'accueil du Wikipedia [Donne artiste](https://it.wikipedia.org/wiki/Progetto:WikiDonne/Donne_artiste/Voci)

La première étape du travail consiste à créer un ficher excel, que vous trouvez dans la section code, avec les individus que nous allons analyser à l'intérieur. 

Dans ce fichier: 
 * chaque feuille (ou table) correspond à une classe (Personne, Organisation, Lieu) 
 * les lignes des trois tables correspondent aux individus
 * les colonnes des tables correspondent aux propriétés des classes

Après avoir identifié toutes les classes d'objets, sélectionnées en fonction de la problématique (dans nos cas 8), et après avoir décidé personnellement du nom à lui donner, un modèle conceptuel est élaboré.

Dans le modèle conceptuel, les relations entre les classes sont introduites, en particulier lorsqu'il existe une relation n...n, qui dans notre cas sont au nombre de 4.

Après avoir crée les tables dans le modèle conceptuel nous pouvons interroger les données à travers un langage sql ([Définition](https://fr.wikipedia.org/wiki/Structured_Query_Language)).

## Classes Objets 
chaque classe d'objets est au singulier et contient des propriétés

## Personne
---------
   * Nom
   * Prenom
   * notes

## Type artiste 
----------
   * Nom 
   * Definition 
   * notes 
 
## Organisation 
-------
   * Nom  
   * notes

## Lieu
------
   * Nom 
   * Region
   * Cordonnées géographiques
   * notes 

## Artefact (=oeuvre)  
-------
   * Nom
   * Definition
   * notes   

## Type 
----------
   * Nom
   * notes
   
## Sujet artistique 
-------------------
   * Nom
   * notes

## Metier 
------------
   * Nom
   * Definition 
   * notes



