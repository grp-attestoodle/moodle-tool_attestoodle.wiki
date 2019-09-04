## get_learner<p align="right"><a href="./diagrammes_séquences"> Retour </a></p>

On obtient les apprenants à partir de leur formation.  
Pour chaque apprenant on récupère l'ensemble de ses activités validées (course_modules_completion)  
![get_learner](https://user-images.githubusercontent.com/26385729/64235731-40bfc900-cef9-11e9-8c3e-69f70315eaa1.png)
On filtre les activités qui sont associées à la formation :
* trainings_factory::retrieve_activity
  * training::retrieve_activity
    * course::retrieve_activity

Chaque apprenant dispose de l'ensemble de ses activités achevées dans la formation.
### Calcul des temps crédités
Le temps crédité = somme des temps crédités de l'ensemble des activités d'un apprenant, filtré sur l'intervalle saisi.  
Le cumul crédité = somme des temps crédités de l'ensemble des activités d'un apprenant, ayant une date d'achèvement inférieur ou égale à la date de fin saisie.  


