# Génération d'attestation
L'objectif final du plug-in est d'éditer des attestations de suivi de formation pour les apprenants y étant inscrits. Une attestation est alors un fichier PDF contenant diverses informations. Une attestation est définit de manière unique par 3 éléments :
- L'apprenant
- La formation suivie
- La période concernée

Il ne peut exister qu'une seule attestation pour un apprenant, une formation et une période donnés.

## Génération pour un seul apprenant
Sur la page de [rapport détaillé d'un apprenant](detailled_report), le lien **Générer l'attestation** sous le(s) tableau(x) de formation permet de **générer le fichier PDF sur le serveur**. Ce fichier (cette attestation) concerne alors la formation sous laquelle est placé le lien, l'apprenant que l'on est en train de visionner, et la période définit dans le formulaire. 

Une fois le fichier généré (et donc stocké sur le serveur) il est possible de le **télécharger** en cliquant sur le lien **Télécharger l'attestation**. Ce lien n'est présent que si une attestation existe pour l'apprenant, la formation et la période définis.

Il est possible de regénéré le fichier si besoin (modification du [modèle d'attestation](template) par exemple) en cliquant sur le lien **Générer une nouvelle attestation**. L'ancien fichier sera alors supprimé du serveur et remplacé par le nouveau.

## Génération pour toute une formation
Le principe est le même depuis le [rapport global de la formation](global_report) : il est possible de générer les attestations de tous les apprenants en cliquant sur **Générer toutes les attestations** puis de les télécharger en cliquant sur **Télécharger les attestations existantes**. Le fichier téléchargé est **une archive ZIP** contenant tous les fichiers PDF trouvés. Si uniquement quelques attestations ont été générées sur le serveur (_via_ le détail d’un ou plusieurs stagiaires) alors seules ces attestations seront présentes dans l’archive récupérée.