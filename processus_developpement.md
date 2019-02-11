en construction
<p align="right"><a href="./developpeur"> Retour </a></p>

## Processus de développement
L'utilisation de **git** s'est imposée dans un soucis de suivi rigoureux du code source et de son _versionning_. Afin de permettre une lisibilité la plus claire possible de l'avancée des développements et de pouvoir gérer les éventuelles régressions, le suivi strict du présent processus de développement est requis. 

### 1. Les issues
Aucun développement ne doit être initialisé sans qu'il ne réfère à une _issue_ GitHub. Il est possible de commencer un développement à partir d'une issue existante ou bien d'en saisir une nouvelle si celle-ci est absente de la liste. Ont été définis 3 types de développements possibles, chacun pouvant être labellisé en fonction de son importance :
- Les nouvelles fonctionnalités (label _enhancement_)
- Les corrections de bugs (labels _blocking bug_, _bug_, _minor bug_)
- Les améliorations de performance (label _performance_)

Un quatrième type de développement existe, labellisé _warning_ : il concerne les problèmes d'ordre qualitatif pour le code sans qu'ils n'empêchent le produit de fonctionner. C'est le cas par exemple des _VIOLATION_ et _WARNING_ retournées par Travis-CI, ou bien les _ERROR STACK_ remontées directement par Moodle (notamment lorsque le paramètre "Messages de débogage" dans l'_Administration du site_ est définit à "Développeur"). 

### Les branches
Quelque soit le type des nouveaux développements, ceux-ci doivent être fait sur une nouvelle branche **git** créée à partir de la branche **develop**. Cette nouvelle branche doit respectée le nommage suivant :
`issue_[n° issue]_[type de développement]`
où [_type de développement_] aura la correspondance suivante :
* **feature** pour les nouvelles fonctionnalités
* **bugfix** pour les corrections de bugs
* **perf** pour les améliorations de performances
* **warning** pour les warnings. A noté que, pour ce dernier point, il n'est pas indispensable de créer une nouvelle branche : ces corrections peuvent être intégrées lors d'autres développement mais devront, dans ce cas, faire l'objet d'un **commit spécifique mensionnant l'issue concernée**. 


### Les Pull requests
Une fois les nouveaux développements convenablement testés et jugés terminés, une **pull request** peut être initiée vers la branche **develop**. 

L'équipe technique vérifiera alors la bonne mise en oeuvre de la solution technique. Si nécessaire, des échanges pourront se faire dans les _commentaires_ de la pull request afin d'apporter des éclaircissements ou appliquer des correctifs éventuels dans de nouveaux commits. 

Ces étapes terminées, la pull request pourra être acceptée. 

### Fermeture de l'issue
Après acceptation de la pull request, l'_issue_ incriminée sera close par l'équipe technique en indiquant en commentaire la branche destinatrice de la pull request (en principe **develop**) et le commit concerné sous la forme suivante :

`Corrigé sur [nom de la branche] (commit [identifiant de commit])`

### Merge dans master
Si OK et périodiquement, merge de la develop dans la master avec upgrade du numéro de release et du numéro de version, puis nouveau tag. 








[Top](#)
