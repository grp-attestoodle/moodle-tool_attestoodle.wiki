<p align="right"><a href="./developpeur"> Retour </a></p>

**Sommaire :**
* [Introduction](#introduction)
* [Processus de développement](#processus-de-d%C3%A9veloppement)
* [Concepts et règles](#concepts-et-r%C3%A8gles)
  * [Les types de développement](#les-types-de-d%C3%A9veloppement)
  * [Les issues](#les-issues)
  * [Les branches](#les-branches)
  * [Release, version et commit](#release-version-et-commit)
  * [Les Pull requests](#les-pull-requests)
  * [Etiquetage des fusions sur _master_](#etiquetage-des-fusions-sur-master)

## Introduction
Pour satisfaire aux exigences de qualité du code, l'utilisation de **Git** s'est imposée.

Les objectifs sont les suivants : 
* tracabilité rigoureuse (au sens qualité du terme) des développements ;
* maitrise des contributions des différents acteurs, prévention notamment 
  * des conflits dans le code en cas de modification croisée ;
  * des regressions ;
* isolation des versions mises en production, de celles en cours de développement
* documentation détaillée de l'historique du projet (d'où le nécessaire soin à accorder à la lisibilité des commits et à leur bon découpage)
* ...

## Processus de développement
La chronologie des opérations est décrite dans le diagramme ci-dessous. Il décrit la succession des opérations à effectuer quand un nouveau travail de développement sur le plugin est initié. Chaque travail de développement étant considéré comme étant le traitement d'une issue.

Pour avoir des détails sur chacune des opérations, se reporter aux chapitres dédiés dans cette page.

![Sélection_371](https://user-images.githubusercontent.com/25685520/58569703-ed254b80-8236-11e9-9e1e-a0fb5a80a183.png)

Un processus complémentaire est aussi défini pour gérer la publication de nouvelles version dans la branche officielle _master_ : 

![image](https://user-images.githubusercontent.com/25685520/58718297-87b79300-83cd-11e9-8369-04f5779fa4e0.png)

_(source de ces 2 diagrammes ouvrables avec [UMLet](http://umlet.com/) : 
[attestoodle_processus_developpement.uxf.zip](https://github.com/grp-attestoodle/moodle-tool_attestoodle/files/3241989/attestoodle_processus_developpement.uxf.zip))_

## Concepts et règles

### Les types de développement
Il existe différent types de tache de développement, que nous nommerons ainsi : 
* **feature** pour les nouvelles fonctionnalités
* **hotfix** pour la correction de bugs impactant, présents dans la branche master
* **bugfix** pour les corrections des autres bugs
* **perf** pour les améliorations de performances
* **warning** pour les warnings. A noté que, pour ce dernier point, il n'est pas indispensable de créer une nouvelle branche : ces corrections peuvent être intégrées lors d'autres développement mais devront, dans ce cas, faire l'objet d'un **commit spécifique mensionnant l'issue concernée**. 

### Les issues
Ce concept géré par github permet l'expression d'un besoin de développement.

#### Ouverture d'une issue
Les issues sont créées soit par un utilisateur qui constate un problème ou exprime une demande, doit directement par un développeur en préalable à l'ouverture d'un nouveau chantier. **Aucun développement ne doit être initialisé sans qu'il ne réfère à une _issue_**.  

Une issue peut être etiquetée pour en préciser l'importance en fonction du type de développement. Plusieurs labels ont ainsi été définis pour ce projet :
- label _**enhancement**_ pour une demande de nouvelle fonctionnalités
- labels _**blocking bug**_, _**bug**_, _**minor bug**_ pour une correction de bug
- label **_performance_** pour une demande d'amélioration de performance
- label **_warning_** pour les problèmes d'ordre qualitatif pour le code sans qu'ils n'empêchent le produit de fonctionner. C'est le cas par exemple des _VIOLATION_ et _WARNING_ retournées par Travis-CI, ou bien les _ERROR STACK_ remontées directement par Moodle (notamment lorsque le paramètre "Messages de débogage" dans l'_Administration du site_ est définit à "Développeur").

#### Fermeture d'une issue

Celle-ci intervient en toute fin du processus de développement décrit dans cette page. 

Les issues seront closes en indiquant en commentaire la branche destinatrice de la pull request (principalement _develop_) et le commit concerné sous la forme suivante :

Corrigé sur [nom de la branche] (commit [identifiant de commit])

### Les branches
Quelque soit le type des nouveaux développements, ceux-ci doivent être fait sur une nouvelle branche **Git** de "travail" créée pour l'occasion. 

Cette nouvelle branche doit respecter le nommage suivant :
`issue_[n° issue]_[type de développement]`
où [_type de développement_] correspond à un des noms définis dans le chapitre concerné

### Release, version et commit
Tous ces termes sont complémentaires.

* _commit_ est une chaîne hashée automatiquement générée par Git, qu'il utilise pour identifier chacun des états du code source. C'est le versionning le plus fin. Exemple de n° de commit : _e075977_ (_e075977339c6016e86b5adc950a104367b05dfc1_ dans sa version longue)
* _version_ est un nombre que Moodle utilise pour identifier chaque version du code source. Plusieurs commits peuvent se partager un même numéro de _version_. Exemple de version : _2019043001_
* _release_ est un numéro composite, destiné à être compréhensible par le plus grand nombre. Exemple de numéro de release : _v1.4.3_

Note : _version_ et _release_ sont gérés manuellement et se trouvent dans le fichier `version.php` à la racine du plugin.

#### Changement de commit
Fait automatiquement par Git, à chaque exécution de la commande `git commit...`.

Il est recommandé de faire des commits très régulièrement, pour avoir un suivi plus fin de l'historique, mais aussi avoir une meilleure lisibilité des changements effectués 
(éviter que les changements importants ne soient noyés dans des modifications mineures). Il faut éviter de grouper dans le même commit des modifications qui ont des objectifs différents, 
par exemple si un nettoyage du code intervient à l'occasion d'une modification et après une réorganisation de celui-ci, on essaiera de dissocier dans 3 commits distincts, le nettoyage, la restructuration et la modification.

#### Changement de release
Un nouveau numéro de release sera généré à chaque fois qu'un des événements décrits ci-dessous se produit.

Le numéro de release est définit comme suit, avec un prefixe "**_v_**" :

`vX.Y.Z`

où 

* **_X_** sera incrémenté lors de mise à jour majeures (changement de paradigme)
* **_Y_** sera incrémenté lors de l'implémentation de nouvelles fonctionnalités
* **_Z_** sera incrémenté lors de corrections de bugs

#### Changement de version

Cette procédure s'inspire des usages Moodle. Pour plus de détails, voir : 
* https://docs.moodle.org/dev/Moodle_versions
* https://docs.moodle.org/dev/Upgrade_API (explique le fonctionnent de l'API upgrade de Moodle)
* https://docs.moodle.org/dev/version.php (décrit le fichier version.php)

La phrase suivante est importante : "_YYYYMMDD is the date of the branching point. If on master, a branch has not happened, so it should be set to the current date. Otherwise it should not be changed (left as it was)_"

"_branching point_" doit être compris comme toutes opérations :
* à la création de la nouvelle branche de travail (au début du travail)
* lors d'une fusion dans une branche stable (à la fin du travail)

Le numéro de version est constitué de plusieurs champs accolés : 
"_YYYYMMDDXX_", avec
* "_YYYYMMDD_" la date (Année sur 4 digits, mois sur 2, jour sur 2) du "_branching point_" 
* "_XX_" un numéro incrémental initialisé à "_00_" pour la première version du jour, ou _XX_ + 1 si une version existe déjà dans la branche avec la date courante.

Par exemple : 
- le 1er mai 2019 Léon fusionne dans la branche "_develop_" sa branche de travail, avant de le faire il créer un dernier commit de mise à jour de `version.php` (et d'`upgrade.php` si besoin) contenant `version=2019050100`
- quelques minutes après, Edmont fusionne une autre branche de travail dans "_develop_", lui aussi créer un dernier commit, avec `version=2019050101`
- 2 heures après, Léon fait une nouvelle fusion de sa branche dans "_develop_", cette fois avec `version=2019050102`
- ...etc

Un nouveau numéro de version sera donc généré : 
* dans le 1er commit à la création d'une branche de travail
* dans le dernier commit juste avant la fusion d'une branche de travail dans "_develop_"
* dans le dernier commit juste avant une fusion vers "_master_"
* dans chaque commit qui inclut un changement de la structure d'au moins une table du plugin en base (Ajout/suppression de table, ajout/modification/suppression de champs). Rappel : Toutes les tables concernées sont préfixées `mdl_tool_attestoodle_`

A chaque changement de numéro de version, ne pas oublier de faire un chercher/remplacer de l'ancien numéro de version dans `db/upgrade.php`, par le nouveau. Plus globalement, il faut **chercher toutes les modifications de `db/upgrade.php` introduites par cette branche depuis sa création et remplacer le numéro de version par le nouveau, dans chacune des nouvelles conditions introduites**.

En effet, pour éviter des problèmes (voir issue #89), le numéro de version doit toujours être en cohérence dans les fichiers suivants : 
* `version.php`
* `db/upgrade.php` 

L'exemple ci-dessous montre 3 taches de développement distinctes (branche A, B et C) réalisées dans des sous-branches dédiées. Chacune des branches inclue un changement de la structure de la base de données (commit avec un fond rouge). En parallèle, un hotfix se produit sur master, avec lui-aussi un changement en base. Il permet d'illustrer l'évolution de la valeur de `$version` dans le fichier `version.php` (par exemple 'version 2019050100' sur le commit c3) et l'évolution associée des conditions dans le fichier `db/upgrade.php` (par exemple 'maj B si version < 2019050100' sur le commit c3, qui signifie qu'en cas d'upgrade vers ce commit, il faudra faire la modif en base introduite par la branche B si la version de départ est < 2019050100) : 

![image](https://user-images.githubusercontent.com/25685520/58694800-2b844d00-8394-11e9-8b1a-86882f834cb2.png)

(source [UMLet](https://umlet.com) : [attestoodle_processus_developpement_versions.uxf.zip](https://github.com/grp-attestoodle/moodle-tool_attestoodle/files/3240648/attestoodle_processus_developpement_versions.uxf.zip))

Cette stratégie permet de garantir la bonne mise à jour de la structure de la base de données dans la plupart des cas d'upgrade, mais ATTENTION, pas tous. Par exemple, un upgrade de c13 vers c14 raterait la mise à jour D faite dans le commit c12 (hotfix sur master). Plus généralement, attention aux upgrades de sous-branche vers branche (s'il y a eu des modifs de BD dans la branche depuis la création de la sous-branche et si le numéro de version a été réactualisé dans la sous-branche).

### Les Pull requests
Le concept de "pull request" est une fonctionnalité apporté par github pour faire exister une étape de validation avant de fusionner des branches.

Pour une documentation plus globale sur les *pull request* : https://help.github.com/categories/collaborating-with-issues-and-pull-requests/

Avec notre organisation, il existe 3 scénarios de fusion possibles avec des conditions différentes :
* d'une branche de travail vers **_develop_** quand le développeur estime avoir fini son développement en cours ;
* de **_develop_** vers **_master_** pour publier un ensemble de changements, après qu'ils aient été testés par un tiers, de préférence dans d'autres conditions.
* d'une branche de travail vers **_master_** pour publier rapidement un "hotfix" quand le développeur a un niveau de confiance suffisant sur sa correction (évidemment ce scénario devrait être aussi rare que possible)

Une fois les conditions satisfaites, une **pull request** peut donc être initiée (voir https://help.github.com/articles/creating-a-pull-request/) vers la branche de destination. 

Si nécessaire, des échanges pourront se faire dans les _commentaires_ de la pull request afin d'apporter des éclaircissements ou appliquer des correctifs éventuels dans de nouveaux commits. 

Systématiquement, avant de valider cette pull request, un dernier commit de mise à jour de version sera inséré, pour :
* Mettre à jour le numéro de `version` dans `version.php` ;
* Contrôler, voire corriger, le nom de `release`, afin d'assurer une cohérence de nommage avec les règles présentées ici et en considérant les autres releases déjà existantes.

Ces étapes terminées, la pull request pourra être acceptée, par le développeur lui-même s'il s'agit d'une fusion vers _develop_ ou d'un hotfix, par un tiers de l'équipe technique pour une fusion vers _master_.

### Etiquetage des fusions sur _master_

Les commits de fusion dans la branche officielle _master_ devront faire l'objet d'un étiquetage avec le numéro de release, pour une meilleure lisibilité de l'historique principal dans Git.

Ce tag aura comme nom que le numéro de release tel qu'il existe dans le fichier `version.php`. 

Exemple : un développement est fait. `version.php` contient la nouvelle release '_v1.4.1_', le dernier commit de ce développement porte le numéro _e05ab2_. Il fait l'objet d'une pull request. Elle est est acceptée, ce qui produit un nouveau commit de fusion dans la branche _master_, le commit _123456_. L'équipe technique exécute alors l'instruction Git `git tag v1.4.1 -m "release v1.4.1 introduisant ..." 123456`

### Mise à jour du wiki

Le présent [wiki](https://github.com/grp-attestoodle/moodle-tool_attestoodle/wiki) documente le projet du point de vue des différents acteurs. En fonction des changements effectuées, la structuration du code (la BDD par exemple), mais aussi l'usage d'Attestoodle peuvent être modifiés. Il faut donc essayer de maintenir une cohérence entre la documentation dans le wiki et **les versions publiées dans la branche _master_**.

[Top](#)
