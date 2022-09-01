Sommaire

* [Accès aux paramètres](#accès-aux-paramètres-dune-formation)
* [Configurer](#configurer-une-formation)
  * [Paramètres de la formation](#paramètres-de-la-formation)
  * [Gestion du modèle](#gestion-du-modèle)
  * [Gestion des jalons](#gestion-des-jalons)
  * [Ajout d'un cours](#ajout-dun-cours)
  * [Gestion des apprenants](#gestion-des-aprenants)
  * [Rapports et attestations](#rapports-et-attestations)

# Accès aux paramètres d'une formation

> _Pour savoir comment accéder aux paramètres d'une formation, voir la page [Accéder à Attestoodle](acces_attestoodle_formation#page-catégorie-de-cours) ou la page [Liste des formations](trainings_list)._

## Déclarer une formation

![image](https://user-images.githubusercontent.com/25685520/187946802-50749466-90c5-4314-bd1c-72ec34aa2764.png)

Pour créer une nouvelle formation Attestoodle, il faut cliquer [Oui]. Une nouvelle formation sera ainsi créée avec pour liste initiale d'espace cours ceux de la catégorie courante. 

Le bouton [Liste des formations] renvoie vers la [liste des formations Attestoodle](trainings_list), qui nécessite des droits particuliers sur la plateforme.

# Configurer une formation

![image](https://user-images.githubusercontent.com/25685520/187948093-af4b54e1-2d05-4e17-b499-a41f49234455.png)

Le formulaire permet, dans différentes rubriques, de configurer 
* des paramètres propres à la formation
* le modèle d'attestation qui sera utilisé
* de définir la constitution pédagogique de la formation et d'accéder à la gestion des jalons de cette formation, voire d'y ajouter des espaces cours en dehors de la catégorie initiale ; 
* d'accéder à la sélection des apprenants concernés par cette formation, mais aussi (quand ils seront spécifiés) : 
  * aux rapports montrant leur avancement (jalons validés) dans la formation ;
  * à la génération et à la récupération des attestations pour ces aprenants.

Tous ces sujets sont développés dans les chapitres suivants.

## Paramètres de la formation
### Nom d'une formation
Par défaut, la formation porte le même nom que sa _Catégorie de cours_ correspondante. Ce nom est utilisée sur les différentes pages d'Attestoodle ainsi que sur les attestations générées. Le champ **Nom de la Formation** permet de personnaliser ce nom. Si ce champ est laissé vide, Attestoodle utilisera alors le nom de la _Catégorie de cours_.

### Autres caractéristiques d'une formation 
_(à compléter...)_

Hormis son nom, il est également possible de définir les informations ci-dessous, et ainsi les faire figurer sur les futures attestations de cette formation : 
* date de début théorique de formation
* date de fin théorique de formation
* durée nominale du parcours de formation complet

## Gestion du modèle
Voir [Sélection et configuration d'un modèle](template_selection)

## Gestion des jalons

La sélection et la définition des jalons se fait au travers d'un formulaire spécifique, accessible en cliquant sur le lien dédié dans cette rubrique.

Voir [Gestion des jalons](manage_milestones)

## Ajout d'un cours

A la création d'une nouvelle formation, les espaces cours qui la composent sont ceux contenu dans la catégorie de cours où la formation Attestoodle a été créée. Ceci étant, il est néanmoins possible d'aller chercher des activités jalons dans des espaces cours en dehors de cette seule catégorie. 

Pour ça, il faut saisir le nom abrégé de la formation à ajouter et cliquer [Ajouter un cours]

![image](https://user-images.githubusercontent.com/25685520/187949955-ad686c3a-ba42-48a4-8687-bbe0dd518498.png)

Un formulaire similaire à celui pour la gestion des jalons s'ouvre pour l'espace cours choisit. Il permet d'y paramétrer les jalons de ce nouvel espace cours.

**/!\ Attention !** Pour que l'espace cours soit bien ajouté à la formation, il faut définir au moins un jalon dans le formulaire en question.

Il est possible de reprendre la définition des jalons de ce cours plus tard, comme pour les autres cours de la formation, via le formulaire de gestion des jalons déjà évoqué.

## Gestion des aprenants
Cette gestion se fait au travers d'un formulaire spécifique, accessible en cliquant sur le lien dédié.

Voir [Gestion des apprenants](manage_learners)

## Rapports et attestations
Dans la rubrique _Apprenants_, un bouton [Rapport global de la formation] s'affiche **DES QU'AU MOINS UN ETUDIANT EST SELECTIONNE**.

![image](https://user-images.githubusercontent.com/25685520/58858600-297a0100-86a8-11e9-8442-b8b570deb7f0.png)

Ce bouton permet d'accéder au [Rapport global de la formation](global_report). Ensuite depuis ce rapport, on peut accéder : 
* au [rapport détaillé](detailled_report) d'un étudiant
* générer des attestations en masse
* télécharger les attestations déjà générées