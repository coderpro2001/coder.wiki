# LIEN POUR LE LIVESHARE

[https://prod.liveshare.vsengsaas.visualstudio.com/join?F41FBF3456F7EF3F587A34E85D78255AE9C3](https://prod.liveshare.vsengsaas.visualstudio.com/join?F41FBF3456F7EF3F587A34E85D78255AE9C3)

## RESUME DE L'EPISODE PRECEDENT

- Mise en pratique d'AJAX
- Introduction aux BDD
- Introduction à PHPmyadmin
- Création d'une BDD
- Création d'une table

## LES BASES DE DONNÉES

Une base de données est est une collection d’informations organisées afin d’être facilement consultables, gérables et mises à jour. Au sein d’une database, les données sont organisées en lignes, colonnes et tables.

Dans les bases de données relationnelles, comme MySQL, une table est un ensemble de données organisées sous forme d'un tableau où les colonnes correspondent à des catégories d'information (une colonne peut stocker des numéros de téléphone, une autre des noms...) et les lignes à des enregistrements, également appelés entrées.

Chaque champ (field) va contenir une donnée (valeur).

Un enregistrement (row) correspond à un élément de la table et contient l'ensembles des valeurs des champs qui caractérisent cet élément.

Si on prend l'exemple d'un organisme de formation qui veut mémoriser la liste de ses apprenant.e.s : chaque apprenant.e sera mémorisé.e par un enregistrement, qui contiendra toutes les informations (champs) sur l'apprenant.e en question.


### COMMENT SE CONNECTER À UNE BASE DE DONNÉES ?

Une BDD est hébergée (stockée) sur un serveur de bases de données auxquel il faut se connecter afin de pouvoir créer, lire, modifier ou supprimer des informations.

On a donc besoin pour ça de :

* connaître le type de base de données (MySQL, PostgreSQL, ...)
* connaître l'adresse du serveur (son IP)
* connaître le nom d'utilisateur de la base de données
* connaître le mot de passe de connexion à la base de données

### LES METHODES DE CONNEXION EN PHP

PHP propose 2 extensions permettant de se connecter et d'interagir avec des bases de données :

#### mysqli (remplace l'extension mysql obsolète)

Usage (POO) :

```
$conn = new mysqli("ADRESSE_SERVEUR_BDD","NOM_UTILISATEUR_BDD","MDP_UTILISATEUR_BDD","NOM_BDD");
```

Ressources :

* doc mysqli by Mozilla [fr] : [https://www.php.net/manual/fr/mysqli.overview.php](https://www.php.net/manual/fr/mysqli.overview.php)

#### PDO (PHP Data Object)

PDO est une extension PHP qui permet d'interagir avec plusieurs types de bases de données (MySQL, PostgreSQL, ...) grâce à des méthodes communes permettant le traitement des données. PDO est disponible depuis la version PHP 5.1 et est aujourd'hui l'extension la plus utilisée 

- Syntaxe

PDO est une classe PHP. Pour pouvoir utiliser ses méthodes il faudra donc créer une **instance** de cette classe

Lors de la création de l'instance, on passe au **constructeur** (méthode __construct()) les paramètres nécessaires pour établir une connexion :

- le DSN (Data Source Name) [string]

Le DSN est composé des éléments suivants :

** le **driver** : le type de BDD à laquelle on se connecte (ex: **mysql**)
-- le **host** : l'adresse du serveur de BDD
-- le **dbname** : le nom de la BDD
-- le **charset** : l'encodage de caractères à utiliser (ex: **utf8**)

- le nom d'utilisateur de la BDD [string]
- le mot de passe correspondant à l'utilisateur [string]
- [optionnel] un tableau associatif d'options [array]

- Utilisation

## SQL

### REQUÊTES SIMPLES

### APPROFONDISSEMENT REQUÊTES [PRATIQUE]

Ressource : [https://sqlbolt.com/](https://sqlbolt.com/)

### EXEMPLES PRATIQUES

### PROJETS



# Enjoy