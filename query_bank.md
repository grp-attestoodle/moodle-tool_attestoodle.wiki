# Banque de requêtes SQL pour Attestoodle

Pour un usage avec le plugin [configurable report](https://docs.moodle.org/400/en/Configurable_reports).

## Requêtes exemple

### Liste des attestations générées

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

Note : 
Ce rapport utilise 3 filtres 'Chercher le texte' (en Français).
