# Jour 76

## Planning du jour 
Toute la journée sauf de 17h à 17h30 : bilan individuel

 - 
 -
 - 

Objectif du jour : rajouter des tables (skills & skill_users) depuis laravel en créant des fichiers de migrations. 
Pour cela, on regarde dans la documentation, rubrique Database -> Migrations : https://laravel.com/docs/7.x/migrations

Comprend le lien entre les tables et les modèles Eloquent : 
https://laravel.com/docs/7.x/eloquent 
https://laravel.com/docs/7.x/eloquent-relationships

Les conventions de nommage d'Eloquent permettent d'accès aux données de la base de manière automatique. 
Un modèle est généralement nommé au singulier, avec une majuscule sur la première de son nom. Par convention, la table correspondant au modèle est nommé comme la modèle au pluriel (en langue anglaise).
Exemple : 
modèle Salary => table salaries
Si le nom de table ne suis pas la convention, on peput l'indiquer dans le modèle (attribut $table)
La clé est en général un entier auto-incrément nommé id. 

Pour créer un fichier de migration, il est recommandé d'utiliser la "boîte à outil" de laravel : la commande php artisan :
```
php artisan make:migration create_skills_table
```
Cette commande permet d'obtenir un fichier de migration pré-rempli, dont le nom contient un horodatage pour connaitre l'ordre des migration. 
Les fonction sont déjà pré-remplie pour créer une table nommée 'skills', cela en interprétant le nom du fichier de migration que l'on a donnée. 

id
name
label

On créé les tables level (pour le niveau de compétence) et level_skill_user, qui est la table associant les compétence à un utilisateur avec un niveua. 
Le nom de la table "essaye" de suivre la convention d'Eloquent, à savoir que les tables d'association sont nommée avec les tables associociées dans l'ordre alphabétique (au singulier) 

``` 
php artisan make:migration create_levels_table 
php artisan make:migration create_level_skill_user_table

```

Une fois des données saisies à la main (pour l'instant), 
on va pouvoir utiliser un outil nous permettant d'utiliser laravel en ligne de commande (juste pour tester)
```
composer require laravel/tinker
```

Pour activer le debug, 
taper dans tinker 
DB::listen(function ($query) { dump($query->sql); dump($query->bindings); dump($query->time); });   