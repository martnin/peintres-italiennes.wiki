Dans cette requête on a calculé et rassemblé les villes dans lesquels les artistes italiennes sont nait et dont elles ont vécu : 
   
    SELECT nom as ville, COUNT(*) as nombre  
    From "v_lieu_personne " as vlp 
             Group by nom 
             ORDER by nom;

Dans cette requête on a calculé le nombre totale des villes : 
    
    SELECT COUNT(DISTINCT nom) 
    From "v_lieu_personne " as vlp;       -- 20 villes différentes