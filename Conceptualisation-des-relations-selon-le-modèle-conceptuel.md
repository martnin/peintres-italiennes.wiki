* personne (pk_personne, nom, prenom, fk_date de naissance, fk_lieu, notes)

* organisation (pk_organisation, nom, fk_lieu, définition, notes)

* metier (pk_metier, nom, définition, notes)

* poursuite (pk_poursuite, fk_activite, fk_metier, fk_organisation,annee_de_debut, annee_de_fin)

* naissance (pk_naissance, date, fk_lieu, notes)

* lieu (pk_lieu, nom, région, longitude, latitude, notes)

* artefact (pk_artefact, nom, date, définition, fk_type, notes)

* type d'activite (pk_type d'activite, nom, définition, notes)

* sujet artistique (pk_sujet artistique, nom, définition, notes)

* relation_sujet artistique_personne (pk_relation sp, fk_sujet artistique, fk_personne, fk_pourstuite)

* relation_technique_personne (pk_relation tp, fk_technique, fk_personne, fk_poursuite)