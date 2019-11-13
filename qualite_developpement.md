### Qualité des développements <p align="right"><a href="./developpeur"> Retour </a></p>

Le Plugin est destiné à être diffusé à la communauté Moodle, aussi nous nous efforçons de respecter les règles de codage de Moodle, entre autre
* Encodage : UTF-8
* Indentation avec 4 espaces par niveau.
* Utilisation des API Moodle.
* Nom des classes, des commentaires, des variables et des méthodes en langue anglaise

Pour nous aider au respect des règles de style de code nous utiliserons le plugin « code checker » (local_codechecker_moodle35_2018070100) et Travis-ci.

|  Modules Travis  moodle-plugin-ci | Résultat              |
|-----------------------------------|-----------------------|
| phplint                           | 48 files. No syntax error found |
| phpcpd                            | 0.00% duplicated lines out of 11511 total lines of code. |
| phpmd  | FOUND 0 ERRORS AND 36 VIOLATIONS |
| codechecker | (OK) exited with 0.  |
| validate | (OK) exited with 0.  |
| savepoints | (OK) exited with 0.  |
| mustache | No relevant files found to process, free pass! |
| grunt | Linted 972 files without errors |
| phpunit | No PHPUnit tests to run, free pass! |
| behat | No Behat features to run, free pass! |

#### Remarques 
grunt indique 972 files, car nous utilisons jquery.  
Les tests phpunit et behat sont en cours de développements.  

Suite à la soumission à Moodle.org, le plugin est accepté par Moodle : 
 * version 0.8 du mardi 22 janvier 2019  
 * version 1.3.1 du lundi 1 avril 2019
 * version 1.7.0 du lundi 8 Juillet 2019
 * version 1.8.0 du mercredi 13 Novembre 2019

Le code est correctement documenté, vous pouvez utiliser 'phpxref' sur les sources pour exploiter la phpdoc.



