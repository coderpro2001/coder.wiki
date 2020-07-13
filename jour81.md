# Laravel : gestion de compétences 

Le but est d'arriver à faire un CRUD permettant de gérer chaque compétence et leur niveau pour un utilisateur. 

Pour cela, nous devons créer le modèle pour la table d'associsation (table pivot) level_skill_user. 

Par convention dans Eloquent, les modèles correspondent à des tables qui ont un id de type entier et auto-incrément. 

Notre table a pour l'instant une clé-primaire composée, pour être sûr que pour une compétence donnée un utilisateur n'a qu'un seul niveau de maîtrise. 
Il faut donc refaire la table pour qu'elle aie un id, et que le couple de clé étrangère `user_id` et `skill_id` n'apparaissent qu'une seule fois dans la table. 
Pour cela on utilise une contrainte d'unicité. 

Une fois le modèle créé, il faut reformaliser les relations entre les différents modèles de notre application. 
Si l'on considère que le modèle de la table `level_skill_user` est nommé Acquisition, on peut décrire les liens suivants : 
  - un utilisateur a plusieurs acquisitions, 
  - une compétences peut être acquise par plusieurs utilisateurs, une compétence a donc plusieurs acquisitions
  - un niveau est représenté dans plusieurs acquisitions, un niveau a donc plusieurs acquisitions.

  Une acquisition n'appartient qu'à un seul utilisateur, pour une seule compétence et n'indique qu'un seul niveau. 


  Exercice 1 : 
   - créer le fichier de migration pour refaire la table level_skill_user, 
   - créer le modèle Acquisition, 
   - formaliser les liens entre les modèles
   - faire le CRUD (controleur et templates blades) 

Exercice 2 : 
 - décrire l'enchaînement des pages de l'application, 
 - créer les routes correspondantes. 

Exercice 3 : 
 - décrire les règles de gestions de l'application. Elles doivent permettre de répondre à des questions telles-que : qui peut modifier le niveau de compétences d'un utilisateur, qui peut gérer les compétences. 
 Il faudra donc décrire les utilisateurs du système et ce qu'ils peuvent faire. 