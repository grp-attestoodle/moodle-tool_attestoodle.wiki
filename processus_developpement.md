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
Nouvelles branches pour chaque feature

### Les Pull requests
une fois que OK, pull request vers la branche develop. Vérification par l'équipe technique, échanges éventuels. Si tout est OK -> pull request acceptée. 

### Fermeture de l'issue
"Corrigé sur develop, (commit xxx)"

### Merge dans master
Si OK et périodiquement, merge de la develop dans la master avec upgrade du numéro de release et du numéro de version, puis nouveau tag. 








[Top](#processus-de-développement)
