<p align="right"><a href="./developpeur"> Retour </a></p>

## Processus de développement
L'utilisation de **git** s'est imposée dans un soucis de suivi rigoureux du code source et de son _versionning_. Afin de permettre une lisibilité la plus claire possible de l'avancée des développements et de pouvoir gérer les éventuelles régressions, le suivi strict du présent processus de développement est requis. 

_NB : ce processus est sujet à être modifié à l'avenir_

### 1. Les issues
Aucun développement ne doit être initialisé sans qu'il ne réfère à une _issue_ GitHub. Il est possible de commencer un développement à partir d'une issue existante ou bien d'en saisir une nouvelle si celle-ci est absente de la liste. Ont été définis 3 types de développements possibles, chacun pouvant être labellisé en fonction de son importance :
- Les nouvelles fonctionnalités (label _enhancement_)
- Les corrections de bugs (labels _blocking bug_, _bug_, _minor bug_)
- Les améliorations de performance (label _performance_)

Un quatrième type de développement existe, labellisé _warning_ : il concerne les problèmes d'ordre qualitatif pour le code sans qu'ils n'empêchent le produit de fonctionner. C'est le cas par exemple des _VIOLATION_ et _WARNING_ retournées par Travis-CI, ou bien les _ERROR STACK_ remontées directement par Moodle (notamment lorsque le paramètre "Messages de débogage" dans l'_Administration du site_ est définit à "Développeur"). 

### 2. Les branches
Quelque soit le type des nouveaux développements, ceux-ci doivent être fait sur une nouvelle branche **git** créée à partir de la branche **develop**. Cette nouvelle branche doit respectée le nommage suivant :
`issue_[n° issue]_[type de développement]`
où [_type de développement_] aura la correspondance suivante :
* **feature** pour les nouvelles fonctionnalités
* **bugfix** pour les corrections de bugs
* **perf** pour les améliorations de performances
* **warning** pour les warnings. A noté que, pour ce dernier point, il n'est pas indispensable de créer une nouvelle branche : ces corrections peuvent être intégrées lors d'autres développement mais devront, dans ce cas, faire l'objet d'un **commit spécifique mensionnant l'issue concernée**. 

> **Attention !** 
> 
> Le fichier **version.php** contient notamment deux informations importantes : le numéro de version et le numéro de release. Dans un soucis de constance ces informations ne doivent pas être modifiées lors des développements, ceci étant fait par l'équipe technique (voir **5. Merge dans master**)


### 3. Les Pull requests
Une fois les nouveaux développements convenablement testés et jugés terminés, une **pull request** peut être initiée (voir https://help.github.com/articles/creating-a-pull-request/) vers la branche **develop**. 

L'équipe technique vérifiera alors la bonne mise en oeuvre de la solution technique. Si nécessaire, des échanges pourront se faire dans les _commentaires_ de la pull request afin d'apporter des éclaircissements ou appliquer des correctifs éventuels dans de nouveaux commits. 

Ces étapes terminées, la pull request pourra être acceptée. 

Pour une documentation plus globale sur les *pull request* : https://help.github.com/categories/collaborating-with-issues-and-pull-requests/

### 4. Fermeture de l'issue
Après acceptation de la pull request, l'_issue_ incriminée sera close par l'équipe technique en indiquant en commentaire la branche destinatrice de la pull request (en principe **develop**) et le commit concerné sous la forme suivante :

`Corrigé sur [nom de la branche] (commit [identifiant de commit])`

### 5. Merge dans mastere
Périodiquement, l'équipe technique mettra à jour, directement sur la branche _develop_, le _numéro de release_ et le _numéro de version_ contenus dans le fichier **version.php**. Un merge de cette branche vers la branche **master**
pourra alors être fait, suivi d'un **tag** sur le commit dudit merge. Ce tag aura le même numéro que le numéro de release nouvellement mis à jour. 

Pour information, le numéro de release est définit comme suit :

`vX.Y.Z`

où 

* **X** sera incrémenté lors de mise à jour majeures (changement de paradigme)
* **Y** sera incrémenté lors de l'implémentation de nouvelles fonctionnalités
* **Z** sera incrémenté lors de corrections de bugs








[Top](#)
