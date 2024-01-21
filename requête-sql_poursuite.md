Dans cette requête nous présentons les parcours académiques et les métiers des artistes et leur temporalité:     

    SELECT p.nom || ", " || p.prenom as nom_personne, prs.annee_de_debut, prs.annee_de_fin, prs.fk_organisation, o.nom as nom_organisation, prs.fk_metier, m.nom as nom_metier 
    FROM poursuite as prs
        Left join personne p
                         on prs.fk_personne = p.pk_personne
        Left join organisation o 
                         on o.pk_organisation = prs.fk_organisation 
        Left join "metier " as m 
                         on m.pk_metier = prs.fk_metier;

Combien et quels femmes ont été autodidactes: 

    SELECT vpp.nom_personne, vpp.nom_organisation
    FROM v_poursuite_personne AS vpp 
            WHERE nom_organisation = 'autodidacte';