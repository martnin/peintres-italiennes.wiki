Dans ce document, nous trouvons une explication rapide des classes d'objets dans le modèle conceptuel. 

Nous trouvons ensuite une explication de leur division en deux groupes :
  * Persistent item  (PI)
  * Temporal entity  (TE)

Dans le modèle conceptuel, nous avons décidé de colorer les tabelles, c'est-à-dire les classes d'objets, avec deux couleurs (orange et vert) afin de montrer leur subdivision de manière plus visuelle. 

# Explication détaillée 
  
**Personne** = artistes italiennes du XVIe jusqu'au XXe siècle. Parmi les femmes artistes, on trouve aussi des hommes, à savoir les pères des femmes artistes. (PI)

**Type d'artiste** = différents types d'artistes, tels que les sculpteurs, les peintres, les portraitistes, etc. (PI)

**Lieu géographique** = Les lieux de naissance des femmes artistes sont répartis entre les villes et les royaumes italiens, avec quelques cas européens. (PI)

**Organisation** = classe dans laquelle on trouve les organisations dans lesquelles les artistes ont étudié, par exemple les académies, les écoles techniques, les ateliers. Dans cette classe, on trouve également l'apprentissage autodidacte, à la maison, mais aussi dans les monastères. (PI)

**Sujet artistique** = les sujets privilégiés par les femmes artistes, tels que les paysages, les portraits, les sujets religieux, politiques et mythologiques. (PI)

**Artefact** = oeuvres d'art (PI)

**Type** = typologies d'oeuvre d'art, tels que sculpture, gravure, peinture, etc. (PI)

**Metier** = le travail effectué par l'artiste, qui peut être un peintre, un sculpteur, mais aussi un poète, un architecte ou, dans de nombreux cas, une religieuse. 

**naissance** = moment où la personne est nait

**Poursuit** = Le fait d'avoir telle occupation ou activité, mais aussi avoir fait telles études, durant telle période. Nous sommes devant à une classe temporalité (TE)

**Realisation** = Le fait d'avoir réalisé telle oeuvre durant telle période. (TE) 

**Temporalite** = Le fait d'avoir une préférence de style et de sujet durant telle période. (TE)

> Il est important de souligner ici que de nombreux artistes exécutent un style et un sujet pendant un certain temps, puis, pour diverses raisons (influences, changements de vie, etc.), en changent et passent à autre chose (de la peinture à la sculpture, des sujets religieux aux sujets mythiques). Malheureusement, il est difficile pour nos femmes peintres italiennes d'identifier ces changements, car dans la plupart des cas, les informations sont lacunaires. 


# Relation entre objets
----------------------
Explication par des exemples de la différence entre les deux typologie de relation :

## Persistent items (**Endurants**) = Relations qui durent dans le temps --> orange
   * Relation entre personne et date : une personne nait à une date 
   * Relation entre personne et lieu: une personne est nait dans un lieu
   * Relation entre personne et père : une personne a un père artiste 
   * Relation entre personne et académie : une artiste a fait son apprentissage dans un académie/écoles/atelier
   * Relation entre oeuvre et personne : une artiste a fait un oeuvre
 
## Temporal Entities (**Perdurants**) = Relations qui changent dans le temps --> vert 
   * Relation entre une personne et le sujet artistique
   * Relation entre une personne et la technique artistique
   * Relation entre une personne et l'exercice d'un métier 
 