# Banque de requêtes SQL pour Attestoodle

Pour un usage avec le plugin [configurable report](https://docs.moodle.org/400/en/Configurable_reports).

## Requêtes exemple

### Liste des attestations générées

Ce rapport liste toutes les valeurs prises en compte dans chacune des attestations générées pour une formation Attestoodle donnée (saisir son id), un étudiant donné (saisir son id), voire une attestation spécifique (optionnel, saisir son id si nécessaire).

Note : il est possible de déduire les ids de l'URL des pages qui s'ouvrent dans Moodle quand on visite la page de gestion d'une formation Attestoodle (chercher le 'trainingid') ou un profil utilisateur (chercher 'id'). Pour l'id de l'attestation, exécuter
une première fois le rapport et utiliser la valeur de la colonne 'certificatid' ensuite.

Note 2 : pour faire le lien avec les jalons décrits dans les autres rapports personnalisés pour Attestoodle (70 et 71) il faut utiliser la colonne module.instance


Requête :

```sql
select 
	concat('<a href="https://ecampus.unicaen.fr/user/view.php?id=', u.id, '">', lower(u.firstname), ' ', upper(u.lastname), '</a>') as pour,
	c.id as certificateid,
	c.filename,
	l.begindate,
	l.enddate,
	from_unixtime(l.timegenerated) as genere_le,
	v.moduleid as "module.instance",
	v.creditedtime as credited_minutes,
	TIME_FORMAT(sec_to_time(v.creditedtime * 60), '%H:%i:%s') as credited
from prefix_tool_attestoodle_certif_log c -- attestation
	join prefix_tool_attestoodle_launch_log l on l.id = c.launchid  -- génération d'attestations
	join prefix_tool_attestoodle_value_log v on v.certificateid = c.id -- valeurs dans les attestations
	join prefix_user u on u.id = c.learnerid
where 1
	%%FILTER_SEARCHTEXT_formation:c.trainingid:=%%
	%%FILTER_SEARCHTEXT_utilisateur:c.learnerid:=%%
	%%FILTER_SEARCHTEXT_attestation:c.id:=%%
order by genere_le, "module.instance"
```

Notes : 
* Ce rapport utilise 3 filtres 'Chercher le texte' (en Français) pour définir les id de 
  * la formation Attestoodle
  * l'utilisateur
  * l'attestation (certificateid)
* Les URLs doivent être adaptées à votre plateforme

### Liste des jalons définis dans une formation

Liste des jalons d'une formation donnée (saisir son id), sans considérer les éventuels achèvements dont les activités associées auraient pu bénéficier.

Note : il est possible de déduire les ids de l'URL des pages qui s'ouvrent dans Moodle quand on visite la page de gestion d'une formation
Attestoodle (chercher le 'trainingid').


Requête :

```sql
Select cc.path as localisation,
	concat('<a href="https://ecampus.unicaen.fr/course/view.php?id=', c.id, '">', c.shortname, '</a>') as cours,
	mm.name as module,
	m.moduleid,
	cm.instance as "module.instance",
	concat('<a href="https://ecampus.unicaen.fr/mod/',mm.name,'/view.php?id=', cm.id, '">', m.name, '</a>') as jalon,
	m.creditedtime as creditable_minutes,
	TIME_FORMAT(sec_to_time(m.creditedtime * 60), '%H:%i:%s') as creditable,
	count(distinct cmc.userid) as nbre_validation
from prefix_tool_attestoodle_milestone m -- jalons
	join prefix_course_modules cm on cm.id = m.moduleid -- modules de cours
	join prefix_modules mm on mm.id = cm.module  -- types de module-- génération d'attestations
	join prefix_course c on c.id = cm.course 
	join prefix_course_categories cc on cc.id = c.category
	left join prefix_course_modules_completion cmc 
		on cmc.coursemoduleid = m.moduleid -- achèvements d'activité
where 1
	%%FILTER_SEARCHTEXT_formation:m.trainingid:=%%
group by m.moduleid
order by cc.path, c.shortname
```

Notes : 
* Ce rapport utilise un filtre de type 'Chercher le texte' (en Français) pour définir l'id de la formation
* Les URLs doivent être adaptées à votre plateforme

### Liste des jalons validés par un étudiant

Liste des activités déclarées comme jalons, pour lesquelles un achèvement d'activité est intervenu pour la formation attestoodle considérée (saisir son id) et l'étudiant considéré (saisir son id également).

Note : il est possible de déduire les ids de l'URL des pages qui s'ouvrent dans Moodle quand on visite la page de gestion d'une formation Attestoodle (chercher le 'trainingid') ou un profil utilisateur (chercher 'id').

Requête :

```sql
Select concat('<a href="https://ecampus.unicaen.fr/course/view.php?id=', c.id, '">', c.shortname, '</a>') as cours,
	mm.name as module,
	m.moduleid,
	cm.instance as "module.instance",
	concat('<a href="https://ecampus.unicaen.fr/mod/',mm.name,'/view.php?id=', cm.id, '">', m.name, '</a>') as jalon,
	m.creditedtime as creditable_minutes,
	TIME_FORMAT(sec_to_time(m.creditedtime * 60), '%H:%i:%s') as creditable,
	if(cmc.timemodified > 0, FROM_UNIXTIME(cmc.timemodified), 'non achevé') as achevement_le,
	concat('<a href="https://ecampus.unicaen.fr/user/view.php?id=', u.id, '">', lower(u.firstname), ' ', upper(u.lastname), '</a>') as par
	-- , u.id as u, cmc.id as cmc, cm.id as cm, m.id as m, mm.id as mm, c.id as c
from prefix_user u
	join prefix_course_modules_completion cmc on cmc.userid = u.id -- achèvements d'activité
	join prefix_course_modules cm on cm.id = cmc.coursemoduleid  -- modules de cours
	join prefix_tool_attestoodle_milestone m on m.moduleid = cm.id -- jalons
	join prefix_modules mm on mm.id = cm.module  -- types de module
	join prefix_course c on c.id = cm.course 
where 1
	%%FILTER_SEARCHTEXT_formation:m.trainingid:=%%
	%%FILTER_SEARCHTEXT_utilisateur:u.id:=%%
order by achevement_le
```

Notes : 
* Ce rapport utilise 2 filtres de type 'Chercher le texte' (en Français) pour définir l'id de la formation et l'id de l'utilisateur
* Les URLs doivent être adaptées à votre plateforme