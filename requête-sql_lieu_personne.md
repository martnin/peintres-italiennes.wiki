Dans cette requête, j'ai relié les classes lieu et personne, c'est-à-dire que j'ai relié ma classe de femmes artistes italiennes à leur lieu d'origine: 

    SELECT l.nom, l.région,p.nom || ", " || p.prénom as nom_personne, pk_lieu
    FROM personne p  
        LEFT JOIN lieu l 
             ON l.pk_lieu = p.fk_lieu
                 ORDER by l.nom