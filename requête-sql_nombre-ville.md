    SELECT nom as ville, COUNT(*) as nombre  -- * on selectionne toute la table et on calcule 
    From "v_lieu_personne " as vlp -- tableau de référence 
             Group by nom 
             ORDER by nom;