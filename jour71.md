# Lien pour le live share : 
https://prod.liveshare.vsengsaas.visualstudio.com/join?E884BB7C07EF83EF5334C312053927784212


## Aujourd'hui 

  - 9h30 - 11h : modélisation de la base de données du brief
  - 11h15 - 12h30 : Gestion des données en PHP
  - 13h30 - 15h30 : suite du code pour le brief
  - 15h45 - 16h30 : A voir (lien de veille) PB réseaux
  - 16h30 - 17h30 : Opquast

## Modélisation des données
 Une première proposition : 
   - Utilisateur(id, username, email, password)
   - Competences(id, username, competence, niveau )

Une deuxième proposition : 
    - utilisateur ( id , nom, prenom; email , password , repeatpassword)
    - data (id, competence , niveau_de _competence, id_utilisateur)

Pour éviter qu'une valeur apparaissent en double dans une table, on peut utiliser une contrainte : UNIQUE
La contrainte PRIMARY KEY implique la contrainte UNIQUE

La première proposition entraîne une redondance de données, c'est à dire que le nom de la compétence est enregistré autant de fois qu'il y a d'utilisateurs. 
La redondance peut mener à l'incohérence des données. 

Pour éviter les problèmes de redondances, on va essayer de séparer les compétences de l'utilisateur, en créant une table niveau. 

Nouvelle proposition : 
  - Utilisateur(id, username, email, password)
  - competence(id_competence, libelle_competence)
  - niveau(id_niveau, libelle_niveau)
  - niveau_utilisateur(id_utilisateur, id_competence, id_niveau)
 Dans la table niveau_utilisateur, le champ id_utilisateur référence l'id dans la table utilisateur. On appelle cela une clé étrangère. 
 La syntaxe SQL est la suivante : 
CREATE TABLE utilisateur(
    id_utilisateur AUTO_INCREMENT, 
    username VARCHAR(50),
    email VARCHAR(250),
    password VARCHAR(250),
    CONSTRAINT pk_utilisateur PRIMARY KEY(id_utilisateur)
);

CREATE TABLE competence(
    id_competence AUTO_INCREMENT, 
    nom VARCHAR(50),
    libelle_competence TINYTEXT, 
    CONSTRAINT pk_competence PRIMARY KEY (id_competence)
);

CREATE TABLE niveau(
    id_niveau INT, 
    libelle_niveau VARCHAR(20),
    CONSTRAINT pk_niveau PRIMARY KEY(id_niveau)
);
-- ceci est commentaire en SQL

 CREATE TABLE niveau_utilisateur(
    id_utilisateur INT, 
    id_competence INT, 
    id_niveau INT, 
    FOREIGN KEY (id_utilisateur) REFERENCES utilisateur(id_utilisateur), 
    CONSTRAINT fk_niveau_utilisateur_competence FOREIGN KEY(id_competence) REFERENCES competence(id_competence),
    FOREIGN KEY id_niveau REFERENCES niveau(id_niveau),
    PRIMARY KEY(id_utilisateur, id_competence)

 );
Voir sur git le fichier brief_competences/bdd-competences./sql

### Utilisation de la base de données en PHP
Pour configurer l'accès à la base, on peut utiliser (mais ce n'est pas obligatoire) un fichier .ini qui contient l'url, le nom d'utilisateur et le mot de passe de connexion à la base. 
Pour traiter ces fichiers il existe une fonction parse_ini_file qui renvoi un tableau associatif. 

Il est recommandé de créer dans la base donnée un utilisateur pour votre application PHP (qui n'est pas l'utilisateur ayant des compétences dans le brief) et de lui donner des droits seulement sur la base de données nécessaire à l'application.

```sql
CREATE USER 'simplon'@'localhost' IDENTIFIED BY 'password'; 
GRANT ALL ON competences_premium.* TO 'simplon'@'localhost';
```

### Gestion des erreurs 
Il est possible de demander à PHP d'afficher toutes les erreurs directement sur sa sortie standard. 
Pour cela il faut mettre dans son code les instructions suivantes :
```php
    error_reporting(E_ALL);
    ini_set('display_error', 1);
```

Il est aussi possible d'indiquer à PDO que lorsqu'il rencontre un problème, il lève une exception. 
```php 
$pdo->setAttribute(PDO::ATTR_ERRMODE, PDO::ERRMODE_EXCEPTION  );
```    
Lors des différents appel aux fonction de PDO ou d'un objet PDOStatment, on pourra récupérer ces exceptions dans un bloc `try{ } catch(Exception $e) { } `.

