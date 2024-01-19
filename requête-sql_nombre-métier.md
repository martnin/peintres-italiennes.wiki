Cette requête présente les différentes métiers de femmes artistes et le pourcentage de leur présence : 

    SELECT nom_metier as metier, COUNT(*) as nombre
    From v_poursuite_personne as vpp 
           Group by nom_metier 
           Order by nom_metier;


Dans cette requête nous présentons combien de ces artistes ont eu aussi un rôle ecclésiastique: 

    SELECT vpp.nom_metier, vpp.nom_personne, vpp.annee_de_debut || ", " || vpp.annee_de_fin as date
    FROM v_poursuite_personne as vpp 
         WHERE nom_metier = 'nonne';