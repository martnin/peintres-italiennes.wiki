    SELECT nom_metier as metier, COUNT(*) as nombre
    From v_poursuite_personne as vpp 
           Group by nom_metier 
           Order by nom_metier;