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

### tool_attestoodle_launch_log

|  id     | timegenerated | begindate | enddate | comment | comment |
|---------|---------------|-----------|---------|---------|---------|
| int(10) | int(10)       | int(10)   | int(10) | text    | int(10) |

Ensemble des demandes de génération de certificat, stock les générations individuelles et collectives.

id = Identifiant technique d'un lancement de génération d'attestation  
timegenerated = Timestamp de la date de lancement  
begindate = Timesatmp désignant la date de début de la période concernant l'attestation  
begindate = Timesatmp désignant la date de fin de la période concernant l'attestation  
comment = Commentaire associé à la demande de génération  
operatorid  =  user.id L'Utilisateur qui à réalisé la demande de génération d'attestation 

### tool_attestoodle_certif_log

|  id     | status      | filename     | trainingid | learnerid | launchid|
|---------|-------------|--------------|------------|-----------|---------|
| int(10) | varchar(11) | varchar(255) | int(10)    | int(10)   | int(10) |

Ensemble des certificats générés, à  1 lancement individuel  on obtient 1 certificat, en collectif nous avons plusieurs certificats par lancement.

id = Identifiant technique des enregistrements.  
status = une valeur parmi {'NEW', 'OVERWRITTEN ','ERROR'} selon que le fichier soit nouveau, écrasé ou en erreur.  
filename = nom du fichier généré dans la zone de stockage de Moodle.  
trainingid = tool_attestoodle_training.id identifiant de la formation.  
learnerid = user.id de l'apprenant.   
launchid = tool_attestoodle_launch_log.id 

### tool_attestoodle_value_log

|  id     | creditedtime | certificateid | moduleid |
|---------|--------------|---------------|----------|
| int(10) | int(10)      | int(10)       | int(10)  |

Ensemble des temps crédités par jalons et par certificat.

id = Identifiant technique des enregistrements.  
creditedtime = Nombre de minute crédité.  
certificatid = tool_attestoodle_certif_log.id  
moduleid = course_modules.id  

### tool_attestoodle_template

|  id     | name        | timecreated | userid  | timemodified|
|---------|-------------|-------------|---------|-------------|
| int(10) | varchar(35) | int(10)     | int(10) | int(10)     |

Ensemble des modèles d'attestation, le modèle par défaut a pour nom ='Site'

id = l'identifiant technique du modèle.  
name = le nom du modèle.  
timecreated = la date de création du modèle.  
userid = le créateur du modèle ou le dernier utilisateur à avoir modifier le modèle.  
timemodified = la date de modification.  

