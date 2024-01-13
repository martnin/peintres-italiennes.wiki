# Catalogue d'informations 
---------
Ce catalogue contient une liste de classes d'objets, ainsi que de leurs propriétés et relations.

Pour accéder à davantage au corpus, merci de visiter la page d'accueil du Wikipedia [Donne artiste](https://it.wikipedia.org/wiki/Progetto:WikiDonne/Donne_artiste/Voci)

La première étape du travail consiste à créer un ficher excel, que vous trouvez dans la section code, avec les individus que nous allons analyser à l'intérieur. 

Dans ce fichier: 

    * chaque feuille (ou table) correspond à une classe (Personne, Organisation, Lieu) 
    * les lignes des trois tables correspondent aux individus
    * les colonnes des tables correspondent aux propriétés des classes


## Classes Objets 
chaque classe d'objets est au singulier et contient des propriétés

## Personne
---------
   * Nom
   * Prenom
   * notes

## Type d'artiste 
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

## Métier 
------------
   * Nom
   * Definition 
   * notes




# Relation entre objets
----------------------
## Persistent items (Endurants) = Relations qui durent dans le temps 
   * Relation entre personne et date : une personne nait à une date 
   * Relation entre personne et lieu: une personne est nait dans un lieu
   * Relation entre personne et métier du père: une personne a un père qui exerce un métier 
   * Relation entre personne et académie : une artiste a fait son apprentissage dans un académie/écoles/atelier
   * Relation entre oeuvre et personne : une artiste a fait un oeuvre
 
## Temporal Entities (Perdurants) = Relations qui changent dans le temps
   * Relation entre une personne et le sujet artistique
   * Relation entre une personne et la technique artistique 
   
# Conceptualisation des relations selon le modèle conceptuel 
-----------------
* personne (pk_personne, nom, prenom, fk_date de naissance, notes)
* appellation (pk_appellation, pk_person, name, sources, notes)
* organisation (pk_organisation, nom, fk_lieu géographique, définition, notes)
* métier (pk_metier, nom, définition, notes)
* poursuite (pk_poursuite, fk_personne, fk_metier, fk_organisation,annee_de_debut, annee_de_fin)
* date de naissance (pk_date de naissance, date, fk_lieu géographique, notes)
* géographie (pk_géographie, nom, région, longitude, latitude, notes)
* artefact (pk_artefact, nom, date, définition, fk_type, fk_information, notes) 
* technique (pk_technique, nom, définition, notes) 
* sujet artistique (pk_sujet artistique, nom, définition, notes)

* relation_sujet artistique_personne (pk_relation sp, fk_sujet artistique, fk_personne, fk_pourstuite) 
* relation_technique_personne (pk_relation tp, fk_technique, fk_personne, fk_poursuite) 
* relation_lieu_personne (pk_relation lp, fk_lieu, fk_personne) 
* relation_métier paternelle_personne (pk_relation mp, fk_métier paternelle, fk_personne)

