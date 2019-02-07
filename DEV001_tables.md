### tool_attestoodle_training

|  id     |     name    | categoryid |
|---------|-------------|------------|
| int(10) | varchar(255)| int(10)    |

Ensemble des formations Attestoodle.

id = Identifiant technique d'une formation  
name = Nom de la formation, correspond par défaut au nom de la catégorie  
categoryid = course_categories.id

### tool_attestoodle_milestone

|  id     | creditedtime | moduleid |
|---------|--------------|----------|
| int(10) | int(10)      | int(10)  |

Ensemble des formations des jalons.

id = Identifiant technique d'un jalon  
creditedtime = temps crédité (en minute) lors du passage du jalon  
moduleid = course_modules.id
