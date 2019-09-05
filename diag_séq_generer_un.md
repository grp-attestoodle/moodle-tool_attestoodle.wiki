## Génération d'une attestation<p align="right"><a href="./diagrammes_séquences"> Retour </a></p>


A partir du détail d'un apprenant, il est possible de générer une attestation  
![mini_ecr_1elv](https://user-images.githubusercontent.com/26385729/64319346-66fa6d00-cfbc-11e9-8d8f-aaec127c6bc2.png)

Cliquer sur le lien "Générer l'attestation" appel index.php?typepage=learnerdetails&action=generatecertificate...
ce qui déclenche les traitements suivants :
![gener_un_certif](https://user-images.githubusercontent.com/26385729/64319596-0fa8cc80-cfbd-11e9-851d-15c7aec5869e.png)

Create_training_by_category est détaillé [ici](diag_séq_create_training_by_category)  
get_learners est détaillé [ici](diag_séq_get_learner)