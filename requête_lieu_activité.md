Dans ce requête, j'ai relié les classes lieu et activité, c'est-à-dire que j'ai relié ma classe de femmes artistes italiennes à leur lieu d'origine. 

* SELECT fk_lieu, pk_activite, a.fk_naissance, a.nom, a.prénom, l.région
* FROM lieu AS l join activite AS a
* ON (l.pk_lieu = a.pk_activite);