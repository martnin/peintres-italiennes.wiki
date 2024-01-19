Dans cette requête nous présentons la nature des artefact (artiste, date, réalisation, sujet artistique, ...) : 

    SELECT p.nom || ", " || p.prenom AS nom_personne, a.nom AS oeuvre, a.fk_type, t.nom AS technique, a."fk_sujet artistique", sa.nom AS sujet, r."date debout" || ", " || r."date de fin" AS datation 
    FROM artefact AS a 
      LEFT JOIN personne AS p 
            ON a.pk_artefact = p.fk_artefact 
      LEFT JOIN type AS t 
            ON a.fk_type = t.pk_type 
      LEFT JOIN "sujet artistique" AS sa 
            ON a."fk_sujet artistique" = sa."pk_sujet artistique" 
      LEFT JOIN realisation AS r 
            ON a.fk_realisation = r.pk_realisation 
                    ORDER BY datation;  