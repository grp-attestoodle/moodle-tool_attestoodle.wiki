_Page en construction_

# Les modèles d'attestation

## Création d’un modèle d’attestation

> _Pour savoir comment accéder à la création d'un modèle d'attestation, voir la page [Liste des modèles d'attestation](templates_list) ou la page [Paramètres d'une formation](training_parameters)._

Un _modèle d’attestation_ sert à personnaliser la mise en forme et le rendu final des fichiers d’attestation. Ils sont identifiés par leur nom. Chaque modification du nom génère un nouveau modèle.

Le modèle par défaut (appelé **Site**) n’est pas supprimable et les nouveaux modèles sont créés à partir de celui-ci, sans image de fond.

### _Les éléments d’un modèle_

![ecran8a](https://user-images.githubusercontent.com/31622244/54040634-25803500-41c6-11e9-85a8-23e05aa053a5.png)

### L’image de fond

Elle est optionnelle, mais si elle est présente elle détermine le format d’affichage : le modèle sera au format portrait si l’image est plus haute que large, sinon il sera au format paysage.

L’image sera étirée pour remplir la surface de la page. Aussi, pour éviter les déformations, il est préconiser d’utiliser des images de 1400 x 990 pixel avec une résolution de 120ppp (pixels par pouce).
Vous pouvez récupérer l’image **attest_background.png** placée dans le plugin sous le répertoire **~/pix** pour la personnaliser.

Selon votre choix, l’image de fond figurera sur l’ensemble des pages de l’attestation ou uniquement sur la première.

_Astuces :_

- Vous pouvez placer un seul logo, pour cela personnaliser l’image de fond avec un fond blanc et votre logo ou vous le souhaitez sur la page.
- Vous pouvez utiliser un imprimé contenant la désignation des différents champs en image de fond, lors de la présence d’une image de fond les sauts de ligne ne sont pas autorisés, interdisant ainsi la propagation des décalages.
- Pour que l’attestation reste homogène, utilisez une fonte parmi celles proposées ("courier", "helvetica", "times new roman")

### Le tableau des temps crédités

Élément principal de l’attestation, il conditionne les changements de page. Aussi, il est considéré comme point de repère pour les autres données (placées avant ou après le tableau).

Le regroupement des informations (somme des jalons pour un cours ou pour un type d’activité par exemple), sera déterminé au niveau des paramètres d’une formation.

Un administrateur pourra régler le nom des colonnes dans le fichier de langue du plug-in (sous le répertoire **lang**) en modifiant les textes associés aux clefs **activity_header_x_y** pour la première colonne et **activity_header_col_2** pour la colonne des temps crédités.

_Astuce :_

- On peut préserver l’espace sous le tableau en plaçant des littéraux sous le tableau, le débordement du tableau sera autoriser tant que les éléments sous le tableau reste sur la page. Ainsi, avec un élément à 35 mm du bas de la page et un élément sur la dernière ligne de la page, nous somme assuré de préserver une marge de 35mm.

### Les informations avant le tableau

Généralement on placera l’identification de la formation et de l’apprenant avant le tableau.
Ces informations seront placées au début de chaque page ou uniquement sur la première page.

### Les informations après le tableau

![ecran8b](https://user-images.githubusercontent.com/31622244/54040661-39c43200-41c6-11e9-99db-f4c39daba955.png)

Généralement on placera ici les attaches de signatures, à l’aide des littéraux.
Ces informations peuvent être affichées uniquement sur la dernière page ou bien sur toutes les pages.

### Le numéro de page

![ecran8c](https://user-images.githubusercontent.com/31622244/54040720-56606a00-41c6-11e9-9ba7-f9356dbba206.png)

C’est un élément optionnel dont l’affichage est géré indépendamment des 2 groupes ci-dessus.
Son affichage sera selon votre choix :
– Sur chaque page
– Uniquement présent si le document possède plusieurs page
– Jamais présent.
Vous pouvez aussi faire suivre le numéro de page par le nombre total de pages.

### Placement des éléments sur la page

Les éléments sont localisés sur la page à l’aide de coordonnées x et y exprimées en millimètres.
Le point `[0 ; 0]` est situé en haut à gauche de la page. Plus nous allons sur la droite, plus l’abscisse augmente, plus on descend plus les ordonnées croissent.

![17_placement_elements](https://user-images.githubusercontent.com/31622244/52863753-f16ea280-3138-11e9-9a4d-00b810056981.png)

Selon l’orientation de la page, format A4, nous disposons donc de 210 mm par 297 mm, ou de 297 par 210 mm. Aussi, toutes valeurs dépassant 297 sera en dehors du pdf.

_**Attention !** La position désigne la base des textes : aussi, sur la ligne 0, les textes seront écrits au dessus de la page ; la première ligne pleinement visible commence donc à partir de la taille de la fonte utilisée._

Concernant l’alignement : par défaut les textes sont alignés à gauche (**L** pour "left"), donc la valeur de X correspond à la marge laissée à gauche du texte. En choisissant l’alignement à droite (**R** pour "right") la valeur de X correspondra à la marge de droite.

Si vous choisissez un alignement centré (**C** pour "center") le centrage sera calculé sur la largeur de la page avec une marge gauche de X millimètres. Aussi, pour centrer l’élément sur la page, X doit valoir 0.
L’option **J** ("justify" ou "justifié") n’est pas prise en compte actuellement.

**Cas particulier du tableau des temps validés**

Le tableau est positionné à partir de son coin en haut à gauche. Il est possible de définir la largeur qu’occupera le tableau. Pour assurer un affichage lisible du tableau, sa largeur est calculée de sorte à ne jamais être inférieure à 80mm.

_**Attention !** Il n’y a pas de détection de sur-impression : deux éléments peuvent se chevaucher !_

### Ajout d’un texte devant un élément

Si vous n’utilisez pas d’imprimé en fond de page (image de fond), vous pouvez saisir un texte dans la zone Libellé : celui-ci sera alors placé devant l’élément concerné.

## Associer un modèle à une formation

Sur la page de paramétrage d’une formation, le panneau Modèle d’attestation vous permet de déterminer le modèle utilisé pour cette formation.

Dans ce même formulaire, il est aussi possible de modifier les regroupements des temps jalons sur l’attestation. Ces regroupements permettent de définir la manière dont seront agrégées les informations dans le tableau des temps validés : le regroupement par Cours affichera le nom du cours et le total des temps jalons validés pour ce cours. Le regroupement par Type d’activité affichera le total pour chaque type d’activité. Le regroupement par Activité affichera tous les jalons (pas de regroupement).

En sélectionnant un Regroupement niveau 2, l’attestation détaillera les temps jalons niveau 2 dans un sous-ensemble du niveau 1. Exemple : regroupement niveau 1 = Cours, sans regroupement niveau 2, pourra donner le visuel suivant :

![18_regroupement_cours](https://user-images.githubusercontent.com/31622244/52864217-f8e27b80-3139-11e9-9a83-c6390a78c7e7.png)

En définissant le regroupement niveau 2 sur Activités, on pourra avoir le visuel suivant :

![19_regroupement_cours_activites](https://user-images.githubusercontent.com/31622244/52864227-ff70f300-3139-11e9-99c7-71cb86374e23.png)

## Dupliquer un modèle

Il est possible de dupliquer les modèles qui ne sont pas encore utilisés. Il suffit pour cela de modifier le nom d’un modèle, on obtient alors un nouveau modèle qui est la copie exacte du modèle d’origine.

## Supprimer un modèle

On ne peut supprimer que les modèles qui ne sont pas utilisés. Pour cela il suffit de se rendre sur la [liste des modèles d'attestation](templates_list) et de cliquer sur l’icône corbeille sur la ligne du modèle à supprimer.

## Prévisualisation d’un modèle (Aperçu)

Deux prévisualisations existes :

- La première lors de la création/modification d’un modèle : l’attestation d’exemple est alors renseignée avec un ensemble de données fictives.

_NB : il vous faudra enregistrer vos modifications pour qu’elles soient prise en compte lors de la prévisualisation du modèle._

- La seconde au niveau de l’association d’une formation avec un modèle, qui prend en compte le titre de la formation et les regroupements choisis.

