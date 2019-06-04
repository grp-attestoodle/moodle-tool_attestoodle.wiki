# Mise à jour du plug-in

## Mise à jour classique

Une fois [installé](plugin_installation) sur une plateforme Moodle, le plug-in se mettra automatiquement à jour lorsque de nouvelles versions seront publiées. Voir le chapitre _[Mise à jour d'un plug-in](https://docs.moodle.org/3x/fr/Installation_de_plugins#Mise_.C3.A0_jour_d.27un_plugin_.C3.A0_partir_de_Moodle)_ sur Moodle.org pour plus de renseignements.

## Mise à jour avec Git

Cette procédure n'est utilisable que si Attestoodle a été installé avec Git.

1. Ouvrir un terminal sur le serveur qui héberge Moodle (nécessite bien sur les droits d'accès au dit serveur)
1. Se rendre dans le dossier du plugin moodle/admin/tool/attestoodle
1. Mettre à jour le dépôt avec `git pull origin master`
1. Avec son navigateur, visiter la page d'accueil Moodle
1. Accepter la mise à jour de la base de données, si demandé (dans le cas où la mise à jour d'Attestoodle emporte une modification de la structure des tables qu'il utilise)
1. Purger le cache en visitant la page _Administration du site_ -> _Développement_ -> _Purger tous les caches_ (nécessite bien sur les droits administrateur)
