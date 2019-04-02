### Plugin et R.G.P.D. <p align="right"><a href="./developpeur"> Retour </a></p>
Ce plugin enregistre des informations personnels  

Il implémente l'API Privacy de Moodle pour être en conformité avec le **R**èglement **G**énéral sur la **P**rotection des **D**onnées  

Aussi lorsqu'une demande d'obtention des données, le plugin fournit l'ensemble des attestions présentes sur le serveur, ainsi que les informations qui ont permis de générer ces attestations au format json.  

Et lors d'une demande de suppression, toutes les informations de l'apprenant sont supprimées du serveur, s'il s'agit d'une demande émise par un opérateur, les logs enregistrés seront toujours présents mais anonymisés.

N'ayant pas définit de contexte Moodle pour les formations, le plugin ne réalise aucun traitement concernant une échéance de période pendant laquelle les données sont stockées, concrètement les méthodes de traitements par lot : 
 * get_users_in_context  
 * delete_data_for_all_users_in_context  
 * delete_data_for_users  

**Sont sans effets**