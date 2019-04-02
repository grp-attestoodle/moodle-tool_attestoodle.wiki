# Paramètres d'une formation

> _Pour savoir comment accéder aux paramètres d'une formation, voir la page [Accéder à Attestoodle](acces_attestoodle_formation#page-catégorie-de-cours) ou la page [Liste des formations](trainings_list)._

![05_declare_training](https://user-images.githubusercontent.com/31622244/54039523-70e51400-41c3-11e9-854f-08ceb5268598.png)

Cliquer sur le bouton **Retour à la catégorie** renvoie vers la page de la _Catégorie de cours_ ciblée. Le formulaire permet quant à lui de déclarer une formation.

## Déclarer une formation
Pour déclarer une _Catégorie de cours_ comme étant une formation Attestoodle, il suffit de cocher la case **Cette catégorie est une formation** puis de valider le formulaire en cliquant sur **Enregistrer**. De nouveaux paramètres sont alors disponibles pour la formation nouvellement créée. 

![06_confirm_declare_training](https://user-images.githubusercontent.com/31622244/54039535-7b9fa900-41c3-11e9-8a0f-5928d573383c.png)

Le bouton _Retour à la catégorie_ devient **Liste des formations**, qui renvoie vers la [liste des formations Attestoodle](trainings_list).

L'encart grisé en bas de page contient deux liens :
* **Rapport global de la formation** permettant d'accéder au [rapport global](global_report)
* **Gérer les jalons** permettant d'accéder à la [gestion des jalons](manage_milestones)

## Nom d'une formation
Par défaut, la formation porte le même nom que sa _Catégorie de cours_ correspondante. Ce nom est utilisée sur les différentes pages d'Attestoodle ainsi que sur les attestations générées. Le champ **Nom de la Formation** permet de personnaliser ce nom. Si ce champ est laissé vide, Attestoodle utilisera alors le nom de la _Catégorie de cours_.

## Modèle d'attestation d'une formation
Le champ **Modèle d'attestation** permet de sélectionner le [modèle d'attestation](template) à utiliser pour cette formation. Ce modèle doit être créé au préalable pour apparaître dans la liste déroulante. Il est cependant possible de créer un nouveau modèle en cliquant sur le bouton **Créer un nouveau modèle**. 

_NB : Après la création et l'enregistrement d'un nouveau modèle, pensez à raffraichir la page des_ Paramètres d'une formation _pour voir apparaître le nouveau modèle dans la liste déroulante._

Il est également possible d'avoir un _Aperçu_ du rendu du modèle pour cette formation en cliquant sur le bouton **Aperçu**. Cet aperçu prendra alors en compte le modèle, le nom de la formation et les regroupements définis dans le formulaire. Le rendu sera également complété de données fictives pour le _tableau des activités_. 

_NB : Pour que l'aperçu prenne en compte les informations déclarée dans le formulaire il faudra valider le formulaire en cliquant sur le bouton **Enregister**._

## Regroupements
Les champs **Regroupement niveau 1** (obligatoire) et **Regroupement niveau 2** (optionnel) permettent de définir le niveau de détails souhaité pour le _tableau des activités_. 

Le premier permet de regrouper les activités validées en fonction de leurs similitudes : **Cours** permet de regrouper les _jalons_ validés dans un même cours, autrement dit ne sera affiché que le total des jalons validés pour ce cours. Le même principe s'applique pour les **Type d'activité**. Sélectionner **activité** affichera toutes les activités sans regroupement. 

En définissant le _Regroupement niveau 2_ il est possible d'obtenir des détails supplémentaires pour chaque _Regroupement_ définit au _niveau 1_. Déclarer **Activité** par exemple permettra d'avoir la liste complète des activités regroupées par _Cours_ ou _Type d'activité_ (en fonction du critère définit en _Regroupement niveau 1_). 

_NB : Les regroupements niveau 1 et 2 ne peuvent pas être identiques._

**Exemples :**
- Regroupement niveau 1 = Cours
- Regroupement niveau 2 = _Non défini_

![18_regroupement_cours](https://user-images.githubusercontent.com/31622244/54039613-ae49a180-41c3-11e9-8e2c-275d6d72b7a9.png)

***

- Regroupement niveau 1 = Cours
- Regroupement niveau 2 = Activité

![19_regroupement_cours_activites](https://user-images.githubusercontent.com/31622244/54039637-bd305400-41c3-11e9-8169-25cb532035b6.png)

## Contrôle de l'évolution des cours  
### Suppression d'activité jalon

![control1](https://user-images.githubusercontent.com/26385729/55399858-8d6b3680-554c-11e9-911a-72288acd332d.png)

Un encart comme ci-dessus affichera les éventuels jalons qui sont supprimés au niveau des cours.  
Vous ne pouvez que supprimer les jalons en erreurs, ce qui remet à jour le temps total de la formation.  
**Remarque**  
Recréer les activités avec le même nom ne règle pas le problème, car ce ne sera jamais les mêmes activités.  

### Ajout d'activité avec suivi d'achèvement
De même, lorsque de nouvelles activités avec suivi d'achèvement sont ajoutées à un cours faisant partie de la formation, vous êtes informés avec un message comme ci-dessous : 
![notif](https://user-images.githubusercontent.com/26385729/55400528-69a8f000-554e-11e9-8c2c-ceeb98688fe5.png)  
Vous pouvez alors supprimer la notification.