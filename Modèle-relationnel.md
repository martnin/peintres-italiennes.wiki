# Conceptualisation des relations selon le modèle conceptuel 
-----------------
* personne (pk_personne, nom, prenom, fk_naissance, fk_fille de, fk_lieu, fk_metier, fk_sujet artistique, fk_artefact, fk_type d'artiste, notes)
* lieu (pk_lieu, nom, region, longitude, latitude)
* type d'artiste (pk_type d'artiste, pk_person, nom, notes)
* organisation (pk_organisation, nom, fk_lieu, fk_poursuite, définition, notes)
* metier (pk_metier, nom, definition, notes)
* poursuite (pk_poursuite, fk_personne, fk_metier, fk_organisation, annee_de_debut, annee_de_fin, label, définition)
* naissance (pk_naissance, date, fk_lieu, fk_personne, notes)
* artefact (pk_artefact, nom, définition, fk_type, fk_personne, fk_realisation, fk_sujet artistique, notes) 
* realisation (pk_realisation, date_de_debout, date_de_fin, notes)
* type (pk_type, nom, definition, notes)
* sujet artistique (pk_sujet artistique, nom, notes)
