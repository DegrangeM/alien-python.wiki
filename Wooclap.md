Pour importer les questions sur wooclap, il vous suffit d'appuyer sur le bouton "Importer un évènement" 👍 

![image](https://user-images.githubusercontent.com/53106394/142417125-fe2f6c00-4eef-4079-bc21-cf33b78bbe32.png)

Puis de choisir "À partir de Moodle"

![image](https://user-images.githubusercontent.com/53106394/142417266-7992048c-3896-4a90-8255-c92822c56b6d.png)

Vous pouvez ensuite sélectionner le fichier moodle.xml généré via le fichier generer_moodle.py du dossier `exercices/tools`

Remarque : 

- Toutes les questions auront le même nom, les numéros de questions ne correspondent pas aux numéros des exercices puisqu'il s'agit d'une numérotation automatique. Ainsi, si vous n'avez pas modifier les questions, la question n°1 correspondra à l'exercice 0.py (qui est vide puisqu'il ne sert qu'à générer la grille de base), la question n°2 correspondra à l'exercice 1.py, la n°3 a 2.py, etc. En supprimant la question n°1 qui est inutile, on obtient alors la bonne numérotation, mais attention, si vous supprimez certaines questions pour en supprimer une partie, vous perdrez la numérotation. Il n'est donc pas possible d'avoir une numérotation cohérente en conservant uniquement les exercice 36 à 47 par exemple.

- Wooclap est gratuit pour les enseignants de primaire, collège et lycée : https://docs.wooclap.com/fr/articles/2721084-wooclap-est-gratuit-pour-les-enseignants-d-ecoles-primaires-et-secondaires