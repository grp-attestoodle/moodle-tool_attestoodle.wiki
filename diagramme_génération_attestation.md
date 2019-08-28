## La génération des attestions d'une formation<p align="right"><a href="./diagrammes_séquences"> Retour </a></p>


C'est une opération qui peut dépasser la limitation du temps d’exécution serveur (par défaut 30 secondes), aussi elle est réalisée en 2 temps via Ajax.

![principe_ajax](https://user-images.githubusercontent.com/26385729/63844379-6d6b6200-c988-11e9-983b-b06ce2427ef4.png)

### Le traitement se décompose en :  
* Chargement des informations de la formation (pré-traitement)
* 1 ) Pour chaque apprenant de la formation (**preparedinf.php**)
    * déterminer si l'apprenant nécessite une attestation ou non (exclusion des listes)
    * enregistrement des informations calculées en table temporaire
* 2 ) Exploitation de la table temporaire (**ajaxsrvmethod.php**)
    * génération du PDF
    * enregistrement du PDF via API File Moodle

Schéma détaillé

![generer_tt_certif](https://user-images.githubusercontent.com/26385729/63843593-e4076000-c986-11e9-9ee8-469c8cf9d923.png)



