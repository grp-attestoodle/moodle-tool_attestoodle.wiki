<p align="right"><a href="./developpeur"> Retour </a></p>

**Sommaire :**
* [Introduction](#introduction)
* [Processus de développement](#processus-de-d%C3%A9veloppement)
* [Concepts et règles](#concepts-et-r%C3%A8gles)
  * [Les issues](#les-issues)
  * [Les branches](#les-branches)
  * [Release, version et commit](#release-version-et-commit)
  * [Les Pull requests](#les-pull-requests)
  * [Etiquetage des fusions sur _master_](#etiquetage-des-fusions-sur-master)

## Introduction

Ce projet fait l'objet d'un contrôle de révision avec Git.

La présente page entends préciser la manière d'utiliser ce dépôt pour permettre une collaboration harmonieuse entre les différentes équipes qui pourraient travailler au développement d'Attestoodle.

Sachez qu'un projet de test, https://github.com/grp-attestoodle/moodle-tool_attestoodle_test, existe pour disposer d'un Moodle avec lequel Attestoodle est pleinement utilisable et testable.

## Processus de développement

La chronologie des opérations est décrite dans le diagramme ci-dessous. Il décrit la succession des opérations à effectuer quand un nouveau travail de développement sur le plugin est initié. Chaque travail de développement étant considéré comme étant le traitement d'une issue.

Pour avoir des détails sur chacune des opérations, se reporter aux chapitres dédiés dans cette page.

* `(web)` signifie une action à faire sur l'interface web github
* `(cli)` signifie une action à faire en CLI dans le dépôt local du projet Attestoodle.

Coté contributeur (celui qui propose un changement) : 

1. (web) Création d'une issue sur le dépôt github
2. (cli) Depuis `master`, création d'une branche de travail
3. (cli) Autant de fois que nécessaire : 
   1. Modif. du code
   2. Si besoin (modif. de BDD par exemple), mise à jour de `version.php`
   3. `git commit...`
4. (cli) précontrôle de conformité du code source (par exemple avec le plugin Moodle [local_codechecker](https://moodle.org/plugins/local_codechecker)) et corrections éventuelles (voir [la page dédiée à l'intégration continue](continuous_integration) pour plus de détails)
5. (cli)`git push...`
6. (web) Observer le nouveau commit sur github et surveiller le passage au vert de la coche (voir [la doc sur l'intégration continue](continuous_integration))
7. (web) Une fois le code mature et les éventuelles non conformités corrigées, demande de Pull Request sur le dépôt github

Coté validateur (celui qui valide les propositions ) :

1. (web/cli) Examen/test de la proposition
2. (web) Si besoin, communication, ammendement
3. (cli) Validation fusion de la PR dans `master` (voir chapitre plus loin pour le faire avec Git) avec, au passage
   * mise à jour de `$version` et de `$release` dans `version.php` (voir [la doc officielle](https://moodledev.io/docs/4.4/apis/commonfiles/version.php)).
   * complément de `CHANGES.md`
4. (web) Fermeture de l'issue concernée
5. (cli) Etiqueter le commit de fusion avec la release (`git tag v....` et `git push v...` du tag)

### Exemple de la correction de l'issue 176 qui inclut un changement au niveau langage

#### Coté contributeur

Dans la copie de travail locale :
1. Creation d'une branche de travail `issue_176_enhancement`
```
git checkout -b issue_176_enhancement
```
2. Correction locale du code
3. Mise à jour du numéro de version (dans `version.php`) de `2024101701` à `2024101702`, car ce correctif inclut le dossier `lang/`.
4. Ajout de cette nouvelle version à l'index
```
git add -p *
```
5. Validation
```
git commit -m "Addition a of an additionnal check on training form to avoid having '/' character in the training name (because it leads to issue #176)"
```
6. Publication
```
git push origin issue_176_enhancement
```

Sur le dépôt github d'Attestoodle
1. Controler le résultat de la publication (dans l'onglet [Actions](https://github.com/grp-attestoodle/moodle-tool_attestoodle/actions)) pour vérifier que les tests automatiques de l'intégration continue Moodle passent (sinon corriger et publier une nouvelle version)
2. Faire une Pull Request depuis l'onglet [Pull Requests](https://github.com/grp-attestoodle/moodle-tool_attestoodle/pulls) sur notre nouvelle branche (issue_176_enhancement).

#### Coté validateur

1. Préparation acceptation de la Pull Request dans une copie de travail locale, qui inclut la branche `issue_176_enhancement` (`git fetch origin issue_176_enhancement` et `git checkout issue_176_enhancement` si besoin)
```
git checkout master
git merge --no-ff --no-commit issue_176_enhancement
```
2. Mise à jour de `version.php`, avec 
  * version qui passe de `2024101702` à `2025020500`
  * release qui passe de `v1.10.5` à `v1.10.6`
3. Documentation du changement, ajout d'un chapitre sur la nouvelle release `v1.10.6` dans `CHANGES.md`
4. Fin de l'acceptation de la Pull Request
```
git add -p version.php CHANGES.md 
git commit -m "Acceptation pull request #177"
git push origin master
```
5. Mise à jour des tags
```
git tag v1.10.6
git push origin v1.10.6
```

## Concepts et règles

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

Celle-ci intervient en toute fin du processus. 

Les issues seront closes en indiquant en commentaire le commit de validation de la pull request sous la forme suivante.

### Les branches
Quelque soit le type des nouveaux développements, ceux-ci doivent être fait sur une nouvelle branche **Git** de "travail" créée pour l'occasion. 

Cette nouvelle branche doit respecter le nommage suivant :
`issue_[n° issue]_[type de développement]`
où [_type de développement_] correspond à un des noms définis dans le chapitre concerné

### Modification de la structure de la base de données

Rappel : La base de données ne doit pas être directement modifiée, il faut utiliser le processus exigé par Moodle [XMLDB editor](https://docs.moodle.org/dev/XMLDB_Documentation). Voir 

* [upgrade API](https://moodledev.io/docs/4.4/guides/upgrade)
* [db/upgrade.php](https://moodledev.io/docs/4.4/apis/commonfiles#dbupgradephp)

Par exemple si `version.php` n'est pas changé au bon moment et que `db/upgrade.php` n'est pas mis à jour en cohérence et de la bonne manière, cela peut provoquer des problèmes comme vu dans l'issue #89.

### Release, version et commit
Tous ces termes sont complémentaires.

* _commit_ est une chaîne hashée automatiquement générée par Git, qu'il utilise pour identifier chacun des états du code source. C'est le versionning le plus fin. Exemple de n° de commit : _e075977_ (_e075977339c6016e86b5adc950a104367b05dfc1_ dans sa version longue)
* _version_ est un nombre que Moodle utilise pour identifier chaque version du code source. Plusieurs commits peuvent se partager un même numéro de _version_. Exemple de version : _2019043001_
* _release_ est un numéro composite, destiné à être compréhensible par le plus grand nombre. Exemple de numéro de release : _v1.4.3_

Note : _version_ et _release_ sont gérés manuellement et se trouvent dans le fichier `version.php` à la racine du plugin.

#### Changement de commit
Fait automatiquement par Git, à chaque exécution de la commande `git commit...`.

Il est recommandé de faire des commits très régulièrement, pour avoir un suivi plus fin de l'historique, mais aussi avoir une meilleure lisibilité des changements effectués 
(éviter que les changements importants ne soient noyés dans des modifications mineures). Il faut éviter de grouper dans le même commit des modifications qui ont des objectifs différents, par exemple si un nettoyage du code intervient à l'occasion d'une modification et après une réorganisation de celui-ci, on essaiera de dissocier dans 3 commits distincts, le nettoyage, la restructuration et la modification.

#### Changement de version

Cette procédure s'inspire des usages Moodle. Pour plus de détails, voir : 
* https://docs.moodle.org/dev/Moodle_versions
* https://docs.moodle.org/dev/Upgrade_API (explique le fonctionnent de l'API upgrade de Moodle)
* https://docs.moodle.org/dev/version.php (décrit le fichier version.php)

Un changement de version doit être fait : 

* à chaque changement de release (au moment de la fusion dans la branche parente)

* si l'un de ces éléments est ajouté/modifié
  * contenu de `db/`, `js/`, `lang/`
  * une classe autochargée
  * point de configuration
  
Donc si une nouvelle branche de correction d'une issue est créée et qu'aucun des éléments ci-dessus n'a changé, le seul changement de version qui sera à faire est celui au moment de la fusion dans master (c'est-à-dire à la création de la nouvelle release).

Le numéro de version est constitué de plusieurs champs accolés : 
"_YYYYMMDDXX_", avec
* "_YYYYMMDD_" la date (Année sur 4 digits, mois sur 2, jour sur 2). Doit être :
  * mis à la date du jour si c'est une nouvelle version sur `master`
  * laissé en l'état si c'est dans une branche de travail
* "_XX_" un numéro incrémental 
  * initialisé à "_00_" pour une nouvelle version sur `master`
  * à _XX_ + 1 pour une nouvelle version dans la branche de travail (ou sur `master` s'il y a plusieurs versions dans la même journée)

Note : Il est accepté que plusieurs commits aient le même numéro de version, même s'ils sont dans des branches de travail différentes, dès lors que les règles ci-dessus sont respectées.

#### Changement de release

Un nouveau numéro de release sera généré à chaque fusion d'une branche de travail (à la fermeture d'une issue).

Le numéro de release est définit comme suit, avec un prefixe "**_v_**" :

`vX.Y.Z`

où 

* **_X_** sera incrémenté lors de mise à jour majeures (changement de paradigme)
* **_Y_** sera incrémenté lors de l'implémentation de nouvelles fonctionnalités
* **_Z_** sera incrémenté à chaque fusion de branche de travail

Ce sera au validateur de mettre à jour la release au moment de la fusion avec la branche de production (`master` ), afin d'être en mesure de vérifier que les numéros de release choisis n'existent pas déjà dans cette branche.

#### Exemple

L'exemple ci-dessous montre 3 taches de développement distinctes (branche A, B et C) réalisées dans des branches de travail dédiées. Chacune des branches inclue un changement de la structure de la base de données (commit avec un fond rouge). En parallèle, un hotfix se produit sur master, avec lui-aussi un changement en base. Il permet d'illustrer l'évolution des valeurs de `$version` et de `$release` dans le fichier `version.php` , ainsi que l'évolution associée des conditions dans le fichier `db/upgrade.php` (par exemple 'maj A si version < 2019050101' sur le commit c5, qui signifie qu'en cas d'upgrade vers ce commit, il faudra faire la modif en base introduite par la branche A si la version de départ est < 2019050101) : 

![](images/attestoodle_processus_developpement_versions.png)

(source [UMLet](https://umlet.com) : [attestoodle_processus_developpement_versions.uxf.zip](images/attestoodle_processus_developpement_versions.uxf.zip))

Cette stratégie permet de garantir la bonne mise à jour de la structure de la base de données dans la plupart des situations d'upgrade. Par exemple, pour un upgrade ddes commits c1 vers c9, dans le commit de départ, c1, la version est 2019042500, or dans l'`upgrade.php`, dans c9, il est écrit qu'il faut faire la mise à jour de BD introduite en branche A (maj A) si la version de départ est inférieure à 2019051100, B si inférieur à 2019052500 et D (branche master) si inférieur à 2019050100. Ainsi 3 mises à jour de base de données seront faites lors de la première visite d'une page d'administration sur la plateforme. 

### Les Pull requests
Le concept de "pull request" (PR) est une fonctionnalité apporté par github pour faire exister une étape de validation ou un développeur qui propose une modification, appelons-le le "**contributeur**", propose une amélioration à l'équipe de développement, appelons-la le "**validateur**". La validation se fait donc en 2 étapes : 

1. le contributeur créer une PR
2. le validateur accepte la PR, après éventuellement un dialogue avec le contributeur, voire quelques demandes des changements

Pour une documentation plus globale sur les *pull request* : https://help.github.com/categories/collaborating-with-issues-and-pull-requests/

#### Demander une PR

Quand le contributeur pense que son code est suffisament mur pour être soumis pour une intégration en production, une PR peut donc être initiée (voir https://help.github.com/articles/creating-a-pull-request/) vers la branche `master`. 

#### Valider une PR

Si nécessaire, des échanges pourront se faire dans les _commentaires_ de la pull request afin d'apporter des éclaircissements ou de demander des correctifs éventuels dans de nouveaux commits. 

Le validateur pourra examiner la PR depuis l'interface web par exemple. 

Une PR pourra être validée si :

* le validateur ne trouve pas de problème dans les modifs de code introduites
* le test du plugin tel qu'il est dans le dernier commit de la PR ne pose pas de problème
* que les tests d'[intégration continue](continuous_integration) exécutés au dernier push sur github passent

En revanche pour la valider, **merci de ne pas le faire en ligne**, mais plutôt en CLI pour être en mesure de modifier le fichier `version.php` (comme décrit plus haut) au sein du commit de fusion. Ce qui permet d'avoir un historique plus lisible.

Exemple pour valider une PR n°5 provenant de la branche "issue_56_bug" (prérequis : disposer d'un dépôt local propre et à jour avec la prod) :

```bash
git checkout master # se placer sur la branche de prod
git merge --no-ff --no-commit issue_56_bug # initier la fusion (sans la finir)
# Modifier les fichiers qui doivent l'être quand une PR est acceptée (version.php au minimum)
git add version.php CHANGES.md # Ajout du/des fichier/s modifiés au futur commit de fusion
git commit -m "Acceptation pull request #5" # clore la PR, en faisant référence à son numéro après le '#'
git push origin master # Publier cette acceptation de PR 
```

#### Travailler depuis un fork du dépôt officiel

Pour les timides, il est possible de travailler dans son propre dépôt plutôt que dans une branche dans le dépôt officiel. Demander et valider une PR reste possible, mais avec quelques étapes supplémentaires.

Coté contributeur, **Avant de commencer son travail** le contributeur doit faire son fork correctement, c'est-à-dire se connecter au dépôt officiel avec son compte et y demander la création d'un fork. En effet, pour pouvoir faire une PR plus tard, il faudra que le dépôt officiel ait connaissance du fork. Voir https://docs.github.com/en/get-started/quickstart/fork-a-repo.

Au moment de faire la demande de PR, dans la page de comparaison, il faudra cliquer sur le lien "**compare across forks**"

Coté validateur, il faudra au préalable se créer une branche pour y accueillir les commits provenant du fork. Le reste de la procédure reste inchangé.

Exemple pour valider une PR n°6 provenant de la branche "issue_57_bug" d'un fork "toto/essai.git" (prérequis : disposer d'un dépôt local propre et à jour avec la prod) :

```bash
git checkout -b toto-issue_57_bug # créer une branche pour accueillir le code de la PR
git pull https://github.com/toto/essai.git issue_57_bug # y-récupérer le code de la PR
# la suite se fait selon la procédure déjà décrite
```

### Les Releases

#### Etiquetage de la nouvelle release sur _master_

Les commits de fusion dans la branche officielle _master_ devront faire l'objet d'un étiquetage avec le numéro de release, pour une meilleure lisibilité de l'historique principal dans Git.

Ce tag aura comme nom que le numéro de release tel qu'il existe dans le fichier `version.php`. 

Exemple : un développement est fait. `version.php` contient la nouvelle release '_v1.4.1_', le dernier commit de ce développement porte le numéro _e05ab2_. Il fait l'objet d'une pull request. Elle est est acceptée, ce qui produit un nouveau commit de fusion dans la branche _master_, le commit _123456_. L'équipe technique exécute alors l'instruction Git.

```bash
git tag v1.4.1 -m "release v1.4.1 introduisant ..." 123456
git push origin v1.4.1 # déclenche aussi le workflow de publication sur moodle.org
```

#### Publication d'une nouvelle release sur moodle.org

Depuis la realease v1.10.1 (en particulier du commit [3484cb4](https://github.com/grp-attestoodle/moodle-tool_attestoodle/commit/3484cb4ff4848062b153e4a705b8bf322470e5e8)), l'opération décrite ici **n'est plus nécessaire**. En effet, l'etiquetage de chaque release, décrit au chapitre précédent, déclenche automatiquement le workflow github `Releasing in the Plugins directory` qui créer automatiquement la nouvelle release sur [moodle.org]( https://moodle.org/plugins/tool_attestoodle).

Pour plus d'infos, voir la page [intégration continue](continuous_integration).


```
   Procédure obsolète :
   
   1. Récupérer une archive zip du projet (par exemple depuis github, ce qui reviens à télécharger : https://github.com/grp-attestoodle/moodle-tool_attestoodle/archive/refs/heads/master.zip)
   2. Modifier l'archive pour renommer le dossier à la racine, en 'attestoodle'
   3. Se connecter sur https://moodle.org/plugins/tool_attestoodle (il faudra utiliser un compte sur la liste des 'maintainers' du plugin)
   4. Ouvrir l'onglet `Developer zone`, cliquer sur `Add a new version`
```

### Compatibilité Moodle

La liste des versions de Moodle compatibles avec Attestoodle, affichées sur la page d'accueil du plugin sur moodle.org 

* dépend de la valeur de `$plugin->supported` tel que renseigné dans `version.php` du présent projet.
* est mise à jour automatiquement lors de la publication d'une nouvelle release (d'Attestoodle). Voir chapitre sur la publication des releases, dans la présente page.


### Mise à jour du wiki

Le présent [wiki](https://github.com/grp-attestoodle/moodle-tool_attestoodle/wiki) documente le projet du point de vue des différents acteurs. En fonction des changements effectuées, la structuration du code (la BDD par exemple), mais aussi l'usage d'Attestoodle peuvent être modifiés. Il faut donc essayer de maintenir une cohérence entre la documentation dans le wiki et **les versions publiées dans la branche _master_**.

[Top](#)
