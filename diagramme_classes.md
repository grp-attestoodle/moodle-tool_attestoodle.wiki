### Diagramme de classe
Pour plus de flexibilité le projet fut commencé en objet :

![attestoodle_diag_classe](https://user-images.githubusercontent.com/26385729/52468627-931a5080-2b89-11e9-9c2c-2c2a644a029f.png)

Les compositions en bleu, offrent l'accès aux formations suivis à partir d'un apprenant.  
Depuis la mise en place du fil d'Ariane, il n'est plus nécessaire d'utiliser ce cheminement et il sera retiré dans une prochaine version.

Ces classes métiers sont enrichies par les fabriques et classes outils suivantes:  

![diagramme2_attest_classe_complet](https://user-images.githubusercontent.com/26385729/52469361-80a11680-2b8b-11e9-9305-33df0af3eb2e.png)

Cette première étude constitue plus une preuve de concept qu'une réelle application, en effet il est illusoire de monter en mémoire l'ensemble des formations en mode 'EAGER' en pensant que l'on aura toujours assez de mémoire.  

