### Diagramme de classe <p align="right"><a href="./developpeur"> Retour </a></p>
Pour plus de flexibilité le projet fut commencé en objet :

![attestoodle_diag_classe](https://user-images.githubusercontent.com/26385729/52468627-931a5080-2b89-11e9-9c2c-2c2a644a029f.png)

Les compositions en bleu, offrent l'accès aux formations suivis à partir d'un apprenant.  
*Depuis la mise en place du fil d'Ariane, il n'est plus nécessaire d'utiliser ce cheminement et il sera retiré dans une prochaine version.*

Ces classes métiers sont enrichies par les fabriques et classes outils suivantes:  

![diagramme2_attest_classe_complet](https://user-images.githubusercontent.com/26385729/52469361-80a11680-2b8b-11e9-9305-33df0af3eb2e.png)

Chaque fabrique hérite de la classe singleton et s’appuie sur db_accessor pour récupérer les instances sérialisées en BDD, ces fabriques conservait les instances réalisées dans un tableau, de sorte à limiter le nombre de requête.  

Cette première étude constitue plus une preuve de concept qu'une réelle application, en effet il est illusoire de monter en mémoire l'ensemble des formations en mode 'EAGER' en pensant que l'on aura toujours assez de ressource.  

La suite des développements fut réalisé sur un mode fonctionnelle, sans introduction de nouvelle classe, et couvrent les points suivants : 
 * Gestion des modèles d'attestation (répertoire /classes/gabarit).
 * Génération des attestations en mode asynchrone (rép /classes/generated).
 * Mise en place du fil d'Ariane
 * Ajout de filtre sur les activités
 * Suppression de tous les chargements complet de table en mémoire (version du 07 février 2019)

Vous pouvez télécharger le diagramme de classe au format DIA zippé [ici](https://github.com/grp-attestoodle/moodle-tool_attestoodle/files/2844487/attest_classes_complet.zip)

#### Modifications du 25/04/2019  
Suite à la mise en place du concept de formation, les apprenants sont désormais en agrégation avec les formations. Cette agrégation remplace celle avec les cours 
![attestoodle_classes](https://user-images.githubusercontent.com/26385729/56945605-03e95d00-6b28-11e9-9bc8-acff6c17b0ba.png)