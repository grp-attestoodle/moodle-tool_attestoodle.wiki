On obtient les apprenants à partir de leur formation.  
Pour chaque apprenant on récupère l'ensemble de ses activités validées (course_modules_completion)  
On filtre les activités qui sont associées à la formation 
 trainings_factory::retrieve_activity
       training::retrieve_activity  
           course::retrieve_activity
              
