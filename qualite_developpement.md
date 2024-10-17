### Qualité des développements <p align="right"><a href="./developpeur"> Retour </a></p>

Le Plugin est destiné à être diffusé à la communauté Moodle, aussi nous nous efforçons de respecter les règles de codage de Moodle, entre autres
* Encodage : UTF-8
* Indentation avec 4 espaces par niveau.
* Utilisation des API Moodle.
* Nom des classes, des commentaires, des variables et des méthodes en langue anglaise

Pour nous aider au respect des règles de style de code nous utiliserons le projet [moodle-plugin-ci](https://moodlehq.github.io/moodle-plugin-ci/).

Pour aider à corriger les erreurs et avertissements détectés, nous recommandons l'installation du plugin Moodle [local_codechecker](https://github.com/moodlehq/moodle-local_codechecker) dans le Moodle où Attestoodle est testé. Ce plugin permet de tester, voire de corriger Attestoodle en amont d'une soumission ("push") sur github. 

Pour plus de détails, voir la page dédié à l'[intégration continue](continuous_integration.md)

#### Remarques 

grunt indique 972 files, car nous utilisons jquery.  
Les tests phpunit et behat sont en cours de développements.  

Suite à la soumission à Moodle.org, le plugin est accepté par Moodle : 
 * version 0.8 du mardi 22 janvier 2019  
 * version 1.3.1 du lundi 1 avril 2019
 * version 1.7.0 du lundi 8 Juillet 2019
 * version 1.8.0 du mercredi 13 Novembre 2019

Le code est correctement documenté, vous pouvez utiliser 'phpxref' sur les sources pour exploiter la phpdoc.



