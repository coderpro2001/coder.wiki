Pour rajouter l'avatar de l'utilisateur : 
  - Modification de la BDD pour le champ 'avatar' : fichier de migration !!!
  - Il a fallu ajouter un champ de formulaire (input type file)
  - Configurer le répertoire public, qui contient les photos (avatar), mais aussi les fichiers CSS, jS ...
        - faire le lien entre le répertoire public et storage
  - UserController : 
        - récupérer le chemin de l'image, vérifier que l'image est bien uploadée (téléversée).
        - Création d'une variable, récupération de la variable de formulaire validée ($validatedData)
        - récupération du nom original : getClientOriginalName()
        - Rajout d'un timestamp sur le nom de l'image pour l'unicité
        - On stocke sur le disque grâce à l'objet Storage
        - On vérifie s'il a déjà un avatar. Si c'est le cas, on supprime l'ancien (i.e. l'image dans le storage)
        - on ajoute le nouvel avatar (le chemin d'accès à l'image) 
        - on sauvegarde en base de données (avec la fonction $user->update())

        Lors de la suppression d'un utilisateur, on pourrait envisager de supprimer l'image corresopndant à son avatar.
  - Dans les vues : à chaque utilisateur affiché, on rajoute l'affichage de l'avatar 
        - app.blade.php (pour avoir l'avatar dans la barre supérieure)

Pour gérer les niveaux de compétence d'un utilisateur : 
  - il faut créer un modèle qui correspond à la table level_skill_user
  - !!! Attention : les modèles ne permettent pas de gérer les clés primaires composées  (c'est à dire une clé primaire composée de plusieurs colonnes : l'ensemble des valeurs des colonnes forment la clé)
        - Il faut modifier la table level_skill_user pour 
                - supprimer la clé primaire composée (skill_id, user_id)
                - rajouter un id (integer auto-increment)
                - faire en sorte que le couple skill_id et user_id soit unique : on utilisera les contraintes d'unicités
        - !!! Attention : sqlite ne permet pas de faire ça : il faut supprimer la table et la re-créer
  - Model : proposition de nom : 
        - LevelSkillUser : ça "colle" au nom de la table selon la convention d'Eloquent (l'ORM) 
        - Acquisition : c'est un choix personnel ( nico (c)) mais il faudra indiquer le nom de la table. 
  - Model : 
        - Rajouter les relations entre le modèle, et les autres modèles : User, Skill, Level
        - Rajouter dans les relations "inverses" dans Skill, User, Level 
  - Controller : On le créé en indiquant le modèle lié au controller :
            `php artisan make:controller AcquisitionController --resource --model=Acquisition`
  - On crée les routes correspondantes. 
        - soit en resource
        - soit chacune à la main. 
        - routes/web.php   
            - on crée la route pour l'index à la main et lui donner un nom. L'idée c'est de pouvoir récuperer l'utilisateur depuis la route 
Remarque : Si on renomme une classe comme on vient de le faire pour AcquisistionController, il faut renommer le fichier qui contient la classe, 
et penser à remplacer par le nouveau nom partout où il est utilisé (dans les routes par exemple).

Remarque suivante : pensez à commenter votre code :) il existe 2 types de commentaires : ceux qui explique ce que fait le code et ceux qui permettent de générer la documentation. 
            - pour tester la route, il nous faut créer une vue qui affichera les résultats. 