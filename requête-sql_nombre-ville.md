    SELECT nom as ville, COUNT(*) as nombre  
    From "v_lieu_personne " as vlp 
             Group by nom 
             ORDER by nom;