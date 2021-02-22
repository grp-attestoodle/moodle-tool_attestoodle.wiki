# Recommandations concernant les jalons

Bien choisir ses [jalons](concept_jalon) n'est pas si facile et une fois qu'ils le sont, bien les configurer et bien gérer les changements ne l'est pas beaucoup plus.

## Choix des jalons

### Caractéristiques individuelles
Techniquement, toutes les activités Moodle qui bénéficient d'un achèvement d'activité (c'est-à-dire à peu près toutes) pourraient être des jalons, cependant il faut garder à l'esprit qu'un jalon indique un certain effort de formation qui ne se limite pas nécessairement à l'activité à laquelle le jalon est associé, mais s'étend à toutes celles qui constituent l'ensemble pédagogique que le jalon sanctionne. Dès lors, l'activité choisie comme jalon doit marquer la fin de cet ensemble. Ce peut être par exemple une activité devoir ou un quiz à réaliser pour évaluer l'ensemble en question.

Une activité jalon doit, entre autres :  
* bénéficier d'un achèvement d'activité, avec des critères d'achèvement qui doivent sanctionner autant que possible la réalisation effective de l'activité (**ne pas utiliser l'auto-achèvement** qui permet à un étudiant de déclarer l'activité achevée, même s'il n'a fournit aucun travail) ;
* ne pas être optionnelle, donc ne pas faire l'objet de restrictions d'accès qui pourraient conduire à ce que des étudiants ne la réalisent pas, de bonne foi, et se retrouvent pénalisés sur leur cumul d'heure ;

### Répartition dans le temps 

Ce point est probablement le plus complexe à gérer. En effet, s'il est attendu que pour un parcours nominal les attestations générées à intervalles réguliers (mensuels par exemple) présentent des cumuls d'heures assez réguliers, il faudra que 
* les étudiants réalisent leurs activités avec une certaines régularité en matière d'étalement dans le temps ;
* la somme des heures des jalons, dont la réalisation est attendue dans chacun des intervalles, soient relativement constante d'un intervalle à l'autre.

Adresser une problématique comme celle-là n'est possible que si la formation a été suffisamment scénarisée dans le temps, en amont, pour que soient connus à l'avance la répartition théorique des activités dans les différents intervalles de temps, pour un étudiant qui ferait un parcours nominal.

Ensuite, l'accompagnement des étudiants, ainsi que les éventuelles restrictions d'accès aux activités doivent encourager les étudiants à réaliser les activités en s'approchant du ou des cheminements scénarisés. 

/!\ Attention dans Moodle, une activité inaccessible à cause d'une restriction d'accès disparait des calendriers Moodle. Pour éviter ce problème, préférer les paramètres de disponibilité spécifiques à chaque type d'activité.

Enfin, la quantification des jalons (nombre d'heures qui leur sont attribués) doit être considérée au regard de l'ensemble et avec cohérence.

## Modifications des jalons

Une fois les jalons posés, le parcours ouvert, les premiers achèvements réalisés par des étudiants et surtout les premières attestations générées et, encore pire, distribuées, il convient de prendre toutes les précautions avant d'ajouter, modifier ou supprimer des jalons du parcours. En effet, il existe un risque important de générer des incohérences entre attestations, voire d'introduire des ruptures d'équité entre étudiants.

Le plus prudent est de s'**interdire toutes modifications de jalons dans le parcours, dès lors que les premières attestations ont été distribuées et ce jusqu'à ce que les dernières l'aient été**.

Si malgré tout, des ajustements s'imposent en cours d'année, et dans la mesure du possible, il est préférable de regénérer toutes les attestations de la formation, **depuis le début et pour tous les étudiants**. Cette nouvelle série ayant pour vocation à remplacer la précédante. C'est évidemment plus compliqué si cette précédante a déjà été distribuée.

Pour comprendre la recommandation ci-dessus, il faut garder à l'esprit les points suivants : 
* si une activité jalon est supprimée ou qu'elle n'est plus considérée jalon ou que son temps jalon est modifié, toutes les attestations générées avant ce changement auront été calculées sur une base différente de celles générées après, sans oublier que l'impact va au delà des seules attestations concernant la période où intervient le changement, car les suivantes font figurer un cumul sur l'ensemble de la formation, qui, lui aussi, verra ses bases de calcul modifié.
* si une activité qui n'était pas déclarée jalon avant le devient après, l'impact potentiel s'étendra à toutes les attestations générées après, mais aussi potentiellement à celles générées avant, car ces dernières concernent une période antérieure où la nouvelle activité jalon a peut-être déjà fait l'objet d'achèvement alors même qu'elle n'était pas encore jalon. 

Les conséquences peuvent être nombreuses et parfois inattendues. Par exemple : 
* l'étudiant A qui aura validé le jalon avant le changement se verra crédité un temps différent de l'étudiant B qui validerait le même jalon, mais après ; 
* l'étudiant qui aurait un cumul annuel, X, sur l'attestation avant changement, puis un autre, Z, sur la suivante, avec Y heures obtenues sur la période de cette nouvelle attestation, pourrait légitimement s'étonner des chiffres car le Z en question ne sera pas X + Y, mais un nouveau cumul X' tel qu'il serait calculé après modification du jalon + Y. Ce qui lui laissera penser qu'Attestoodle dysfonctionne et se trompe dans ses calculs ;
* si une attestation déjà générée avant le changement est regénérée ensuite, elle intègrera des chiffres différents, ce qui peut être problématique si l'objet de cette re-génération n'est pas d'en avoir une version corrigée, mais par exemple de répondre à la perte du document ;
* ...


