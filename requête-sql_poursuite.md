_SELECT_ p.nom || ", " || p.prénom as nom_personne, prs.annee_de_debut, prs.annee_de_fin, prs.fk_organisation, o.nom as nom_organisation, prs.fk_metier, m.nom as nom_metier     
     _FROM_ poursuite as prs      
          _LEFT JOIN _personne p ON prs.fk_personne = p.pk_personne      
          _LEFT JOIN_ organisation o ON o.pk_organisation = prs.fk_organisation         
          _LEFT JOIN_ "metier " as m ON m.pk_metier = prs.fk_metier