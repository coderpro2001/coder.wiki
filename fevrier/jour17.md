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

Syntaxe (POO) :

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

1.  le **driver** : le type de BDD à laquelle on se connecte (ex: **mysql**)
2. le **host** : l'adresse du serveur de BDD
3. le **dbname** : le nom de la BDD
4. le **charset** : l'encodage de caractères à utiliser (ex: **utf8**)
5. le **port** [optionnel]: si le serveur de BDD tourne sur un port spécifique

- le nom d'utilisateur de la BDD [string]
- le mot de passe correspondant à l'utilisateur [string]
- [optionnel] un tableau associatif d'options [array]

Ressources :

- la méthode __contruct() de la classe PDO [fr] : [https://www.php.net/manual/fr/pdo.construct.php](https://www.php.net/manual/fr/pdo.construct.php)

Syntaxe :

```
$conn = new PDO("mysql:host=127.0.0.1;dbname=blog;charset=utf8", "root", "");
// si la connection ne nécessite pas de mot de passe, on passe en paramètre une chaîne vide
// grâce à l'objet PDO qu'on vient d'instancier, on a accès aux méthodes de la classe PDO
```

:warning: si la connexion réussi on crée une instance de la classe PDO, sinon une **exception** (erreur) sera émise et il faudra la traiter

- Utilisation

Pour intercepter et traiter les erreurs éventuelles, on va utiliser un bloc **try{} ... catch{}**.

Les instructions du bloc try sont exécutées, et en cas d'erreur l'exécution du script s'arrête et on passe dans le bloc catch dans lequel on récupère un objet erreur

```
try {
// code à exécuter si tout est ok
} catch {
// code à exécuter si erreur
}
```

Exemple de connexion en utilisant le bloc **try{} ... catch{}** :²

```
try {
    // on crée une nouvelle instance de la classe PDO et on passe les paramètres de connexion au constructeur (méthode __construct())
    
    $pdo = new PDO('mysql:host=localhost;dbname=blog;charset=utf8', 'root', '');

    // DEBUG : on fait un echo d'un message pour vérifier que la connexion est ok
    echo 'Succesfully connected to database';

    // en cas de problème, on utilise la classe PDOException qu'on passe en paramètre au bloc catch
    // on stocke la nouvelle instance de PDOException dans une variable qui nous donne accès aux méthodes (fonctions) de cette classe
} catch (PDOException $error) {
    // on utilise la méthode getMessage() de la classe PDOException pour afficher le message d'erreur
    echo 'Failed connecting to database : '.$error->getMessage();
}

// si tout s'est bien passé, on est maintenant connecté à la BDD et on peut commencer à faire nos requêtes

```

Ressources :
* utilisation du bloc try ... catch : [https://stackify.com/php-try-catch-php-exception-tutorial/](https://stackify.com/php-try-catch-php-exception-tutorial/)


## LE LANGAGE SQL

Le SQL (Structured Query Language) est un langage permettant de communiquer avec une base de données.

Il permet de créer des requêtes permettant d'effectuer entre autres des opérations CRUD (**C**reate, **R**ead, **U**pdate, **D**elete) sur les données

### REQUÊTES SIMPLES

:warning: toutes les requêtes SQL se terminent obligatoirement par un **;**

- lecture des données : **SELECT**

Ex : `SELECT * FROM users; // sélectionne tous les enregistrements de la table users`

- écriture des données : **INSERT**

Ex : `INSERT INTO users SET firstname, lastname, email VALUES("John", "Doe", "john.doe@gmail.com");`

- mise à jour des données : **UPDATE**

Ex : `UPDATE users set email="j.doe@gmail.com" WHERE id=1; // met à jour la valeur du champ email pour l'enregistrement dont l'id = 1`

- suppression des données : **DELETE**

Ex : `DELETE FROM users WHERE id=1; // supprime l'enregistrement dans la table users où l'ID = 1`

### APPROFONDISSEMENT REQUÊTES [PRATIQUE]

Ressource : [https://sqlbolt.com/](https://sqlbolt.com/)

# Enjoy