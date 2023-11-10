# Catalogue d'informations 
---------
Ce catalogue contient une liste de classes d'objets, ainsi que de leurs propriétés et relations.

Pour accéder à davantage au corpus, merci de visiter la page d'accueil du Wikipedia [Donne artiste](https://it.wikipedia.org/wiki/Progetto:WikiDonne/Donne_artiste/Voci)

## Classe
**Personne** = dans cette classe nous pouvons retrouver les individus (peintres italiennes) avec leur propriétés plus importantes pour répondre à la question de départ, tels que la date de naissance, le lieu de naissance, leur instruction (école/académie fréquentée), et leur occupation (quel type d'artiste: graveur, miniaturiste, peintres, portraitiste).  

**Organisation** = pour organisation nous entendons les écoles/académies/atelier d'art qui ont accueilli comme élèves les femmes peintres italiennes analysées. Outre le nom de l'organisation, nous trouvons également sa localisation, afin de comprendre comment elles sont réparties dans les régions italiennes. Nous pouvons retrouver aussi des autodidactes.   

**Lieu** = dans cette classe, nous trouvons les villes dans lesquelles les femmes peintres ont vécu, la région dans laquelle elles se trouvent et leurs coordonnées géographiques. L'objectif est de voir s'il existe, selon les périodes, des pôles de regroupement et de production, et comment ils évoluent dans le temps. 

**Oeuvre** = dans cette classe, nous étudions les différentes techniques utilisées par les femmes peintres italiennes. Afin de déterminer s'il existe des techniques ou des sujets plus fréquents que d'autres.

**Sujet représenté** = Type de sujet que l'on peut trouver dans les œuvres d'art (portraits d'hommes, portraits de femmes, portraits de personnalités politiques, paysages, objets abstraits, natures mortes, ...) 

**Métier** = Type de travail dans le domaine de l'art effectué par des artistes féminins : peintres, sculpteurs, graveurs, interprètes.

**Métier paternelle** =  Travail exercé par la figure paternelle. Il est intéressant de voir s'il y a beaucoup de filles de peintres qui suivent les traces de leur père

## Personne
---------
   * Nom
   * Date de naissance 
   * Lieu de naissance 
   * Instrution
   * Occupation  

## Organisation 
-------
   * Nom 
   * Type 
   * Lieu 

## Lieu
------
   * Ville 
   * Région 
   * cordonnées géographiques 

## Artefact (=oeuvre)  
-------
   * Nom
   * Date 

## Technique 
------------
   * Nom   

## Sujet artistique 
-------------------
   * sujet représenté 

## Métier 
------------
   * typologie de métier

## Métier paternelle 
--------------------
   * métier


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

