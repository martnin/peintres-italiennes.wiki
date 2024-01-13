_SELECT_ p.nom || ", " || p.prénom as nom_personne, a.nom as oeuvre, a.fk_type, t.nom as technique,
a."fk_sujet artistique", sa.nom as sujet, r."date debout" || ", "|| r."date de fin" as datation    
_FROM_ artefact AS a  
        _LEFT JOIN_ personne AS p _ON_ a.pk_artefact = p.fk_artefac   
        _LEFT JOIN_ "type" AS t _ON_ a.fk_type  = t.pk_type   
        _LEFT JOIN_ "sujet artistique" AS sa _ON_ a."fk_sujet artistique" = sa."pk_sujet artistique"    
        _LEFT JOIN_ realisation AS r _ON_ a.fk_realisation = r.pk_réalisation 
            ORDER by datation

SELECT p.nom || ", " || p.prénom as nom_personne, a.nom as oeuvre, a.fk_type, t.nom as technique,
a."fk_sujet artistique", sa.nom as sujet, r."date debout" || ", "|| r."date de fin" as datation 
FROM artefact AS a 
	Left join personne AS p on a.pk_artefact = p.fk_artefact
	left join "type" AS t on a.fk_type  = t.pk_type  
	left join "sujet artistique" AS sa on a."fk_sujet artistique" = sa."pk_sujet artistique"  
	left join realisation AS r on a.fk_realisation = r.pk_réalisation
				Order by datation