Dans cette requête, j'ai relié les classes lieu et personne, c'est-à-dire que j'ai relié ma classe de femmes artistes italiennes à leur lieu d'origine: 

    _SELECT_ l.nom, l.région,p.nom || ", " || p.prénom as nom_personne, pk_lieu
    _FROM_ personne p  
    _LEFT JOIN_ lieu l _ON_ l.pk_lieu = p.fk_lieu
         _ORDER_ by l.nom