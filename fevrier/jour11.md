## JOUR 11

## LIEN LIVE SHARE VENDREDI

    NOUVEAU LIEN POUR CE MATIN : 

[https://prod.liveshare.vsengsaas.visualstudio.com/join?0148EB5026E2B60B9C26CD8C7F9449EE5A84](https://prod.liveshare.vsengsaas.visualstudio.com/join?0148EB5026E2B60B9C26CD8C7F9449EE5A84)






## RESUME EPISODE PRECEDENT
1. Variables VS constantes  
2. Interpolation de variables    
2. Fonctions et paramètres   
3. Mise en pratique  

## RECAP SUR LES LANGAGES DU WEB

### COTE CLIENT (NAVIGATEUR)

- HTML
La structure de votre page (ou site) web. Le HTML est un langage descriptif composé de balises qui seront interprétées et utilisées par les navigateurs pour structurer l'affichage du contenu

- CSS
Le look, l'esthétique de votre application. Le CSS permet de d'appliquer des styles aux balises HTML. On l'inclut dans un fichier HTML en utilisant une balise **<link />**

- JAVASCRIPT
Javascript est un langage de script permettant de réagir à des **événements** qui ont lieu au sein du navigateur et d'ajouter ainsi des interactions entre l'utilisateur et l'application web. JS permet de manipuler le **DOM** (la structure du document web) et les propriétés CSS.

### COTÉ SERVEUR
- PHP
PHP est un langage de programmation qui est interprété et exécuté côté serveur. Le serveur (Apache, Nginx, ...) intercepte les requêtes en provenance du navigateur et PHP construit la réponse (HTML) qui va être renvoyée. Du code PHP ne peut pas être exécuté dans un navigateur.
PHP a accès au système de fichiers du serveur et permet également d'interagir avec des bases de données.

## VALIDATION DE FORMULAIRES : 3 NIVEAUX

:warning: **Principe de base : soyez paranoïaques et ne faites jamais confiance aux utilisateurs !**

### HTML
Il est possible de spécifier au niveau des balises **input** certains attributs permettant de contrôler en partie la validité des données attendues. En cas d'erreur, le navigateur appliquera une mise en forme spécifique sur les inputs afin d'informer l'utilisateur d'erreurs éventuelles.

Les attributs HTML de validation des inputs ici :

[https://developer.mozilla.org/fr/docs/Web/Guide/HTML/Formulaires/Validation_donnees_formulaire](https://developer.mozilla.org/fr/docs/Web/Guide/HTML/Formulaires/Validation_donnees_formulaire) 

### JAVASCRIPT

On intercepte l'événement **submit** lors de la soumission du formulaire et on contrôle la valeur des inputs.En cas d'erreur on informe l'utilisateur et on bloque l'envoi des données vers le serveur.

### BACKEND (PHP)

C'est la dernière étape de la validation et la plus importante car c'est côté serveur que vous allez interagir avec vos bases de données. Les valeurs reçues en **GET** ou en **POST** doivent absolument être contrôlées et traitées avant d'être utilisées.

PHP fournit des méthodes permettant ce type de traitement :

`trim($str) // permet de supprimer les espaces avant et après une chaîne de caractères`

[https://www.php.net/manual/fr/function.trim.php](https://www.php.net/manual/fr/function.trim.php)

`htmlspecialchars($str) // permet de transformer les caractères spéciaux **&, ", ', <, > ** en entités HTML tout en conservant leur signification`

[https://www.php.net/manual/fr/function.htmlspecialchars](https://www.php.net/manual/fr/function.htmlspecialchars)

`stripslashes($str) // permet de supprimer les antislashs d'une chaîne de caractères`

[https://www.php.net/manual/fr/function.stripslashes](https://www.php.net/manual/fr/function.stripslashes)

`filter_var($str, FILTRE) // permet de filtrer une variable en fonction d'un filtre spécifique`

[https://www.php.net/manual/fr/function.filter-var](https://www.php.net/manual/fr/function.filter-var)

:bulb: Il est possible d'imbriquer les fonctions car chacune retourne une chaîne de caractères qui sera utilisée comme paramètre.

Par ex : `stripslashes(htmlspecialchars(trim($str)));`

Dans cet exemple, **trim()** retourne une nouvelle chaîne de caratères dont les espaces de début et de fin ont été supprimés. Cette **string** est le paramètre que va utiliser **htmlspecialchars()** qui va elle même retourner une string dont les caractères spéciaux sont convertis en entités HTML. A nouveau cette **string** est le paramètre de **stripslashes()**.

## LE PRINCIPE DRY (Don't Repeat Yourself) ET LA REUSABILITÉ

Si vous êtes amenés à réécrire plusieurs fois le même code pour faire les mêmes actions à plusieurs endroits dans vos scripts (par exemple la validation d'inputs dans un formulaire ou le debug d'une variable comme on l'a vu précédemment) vous avez tout intérêt à extraire ce code dans une fonction que vous pourrez invoquer quand vous en aurez besoin et autant de fois que nécessaire. C'est le principe **DRY**.

Pour en savoir plus : [https://fr.wikipedia.org/wiki/Ne_vous_r%C3%A9p%C3%A9tez_pas](https://fr.wikipedia.org/wiki/Ne_vous_r%C3%A9p%C3%A9tez_pas)

### LES AVANTAGES

* Eviter la duplication de code : un code dupliqué est source d'erreurs

* Faciliter la maintenance : si vous devez modifier du code ou le débugger vous n'aurez à le faire qu'à un seul endroit

* Réusabilité : une fois votre fonction créée, vous pourrez l'invoquer partout où vous en aurez besoin.

* Lisibilité : votre code sera plus léger et lisible, en particulier si vous nommez correctement vos fonctions et vos variables.

:bulb: Le nom d'une fonction devrait être ou au moins contenir un verbe, puisqu'une fonction représente une **action**

Par ex :

`function addNumbers ($nb1, $nb2) {
return $nb1 + $nb2;
}`


### CAS D'UTILISATION

Dans le cas du projet **fom_validation**, vous avez créé 2 fonctions **validateInput()** et **comparePwd()** dans un fichier **validator.php** que vous pouvez **require** quand vous en avez besoin. Si vous regardez votre script de validation du formulaire il est beaucoup plus lisible et si vous deviez modifier vos conditions de validation, vous n'auriez qu'à modifier votre fonction dans le fichier validator.php. 

## INTRODUCTION A LA POO (Programmation Orientée Objet, ou OOP en anglais)

Votre fichier **validator.php** contient 2 fonctions qui sont chargées de valider des données.

On pourrait très facilement convertir ce fichier en **classe** PHP.

### UNE CLASSE C'EST QUOI ?

C'est une fabrique à objets. Elle décrit quelles sont les caractéristiques ou **propriétés** de l'objet à créer, ainsi que les actions ou **méthodes** qu'il peut faire. On appelle **méthode** une fonction dans une classe.

Une classe va vous permettre de créer autant de fois que nécessaire un objet dont vous pourrez personnaliser les propriétés. Les objets créés sont appelés des **instances** de la classe.

Dans notre cas, vous avez créé une classe **Validator** qui a 2 méthodes :

* validateInput()
* comparePwd()

### LA SYNTAXE

Pour créer une classe on utilise le mot clé **class** suivi de son nom (par convention le nom d'une classe commence par une **majuscule**) et d'une paire d'accolades qui est le corps de la classe.

Dans notre cas la classe **Validator** ressemblait à ça : 

```
class Validator {

public function validateInput() {
// code à exécuter
}

public function comparePwd() {
// code à exécuter
}

}
```

### COMMENT CRÉER UN OBJET À PARTIR D'UNE CLASSE ?

Pour ça, on crée une nouvelle **instance** de l'objet qu'on stocke dans une variable. Une fois l'objet créé, on aura accès à ses **propriétés** et ses **méthodes** .

Par ex : `$user = new User(); // crée une nouvelle instance de la classe User et la stocke dans une variable`

Supposons que la classe User ait une propriété **name** et une méthode **sayHello()**, on y accéder avec l'operateur d'objet **->**

Par ex : 

`echo $user->name; // affiche la valeur de la propriété name de l'objet $user`

`$user->sayHello(); // invoque la méthode sayHello() de l'objet $user`

Une ressource ici sur les classes et leur utilisation : [https://www.php.net/manual/fr/language.oop5.php](https://www.php.net/manual/fr/language.oop5.php)

Une autre ressource ici by Pierre Giraud : [https://www.pierre-giraud.com/php-mysql-apprendre-coder-cours/introduction-programmation-orientee-objet/](https://www.pierre-giraud.com/php-mysql-apprendre-coder-cours/introduction-programmation-orientee-objet/)

## CREATION D'UN SYSTEME DE ROUTING ET DE TEMPLATES BASIQUE

### LE CONCEPT

La page **index.php** va intercepter les **routes** (les chemins) reçu dans l'url et afficher dans le body le template correspondant. Si par exemple on reçoit la route **about** on va faire un **require** du template **about.php** correspondant et l'afficher.

Si aucune route ne correspond, on affichera le template **404.php** .

### COMMENT ?

Si on doit récupérer des infos dans l'url, elles seront transmises en **GET**. On peut donc les récupérer grâce aux superglobales **$_REQUEST** (qui contient **$_GET** , **$_POST** , et **$_COOKIE** ) ou tout simplement **$_GET** .

Un paramètre passé dans l'url est une ensemble **clé** , **valeur** (comme pour les tableaux associatifs).
On a d'abord la clé (le nom du paramètre) puis sa valeur.

Par ex : `id=1, reponse=42, page=home, ...`

Si on veut récupérer la valeur d'un paramètre page au niveau d'index.php, on aura une url qui ressemble à ça : 

`localhost:/mon_projet/index.php?page=nom_de_la_page`

Le premier paramètre est séparé du nom de fichier par le délimiteur **?** . Les paramètres suivants s'il y en a seront séparés par des **&** :

`localhost:/mon_projet/index.php?page=nom_de_la_page&article=slug_article`

On doit ensuite construire le nom de fichier à partir de la valeur du paramètre **page** qui a été reçu en utilisant le **.** qui est l'opérateur de **concaténation** en PHP

Par ex : `$template = $_REQUEST['page'] . '.php';`

Ressource sur les opérateurs de concaténation : [https://www.php.net/manual/fr/language.operators.string.php](https://www.php.net/manual/fr/language.operators.string.php)

Il faut ensuite vérifier si on a bien ce nom de fichier dans la liste de nos templates. Pour connaître la liste des dossiers et fichiers contenus dans un dossier, on peut utiliser en autre les fonctions de PHP :

`scandir($folder)` : [https://www.php.net/manual/fr/function.scandir.php](https://www.php.net/manual/fr/function.scandir.php)

`glob($pattern)` : [https://www.php.net/manual/fr/function.glob.php](https://www.php.net/manual/fr/function.glob.php)

qui vont retourner un tableau contenant la liste des dossiers et fichiers présents.

On peut ensuite utiliser la fonction **in_array()** qui va retourner **true** si une valeur existe  dans un tableau, **false** sinon.

`in_array($valeur, $tableau)` : [https://www.php.net/manual/fr/function.in-array](https://www.php.net/manual/fr/function.in-array)

Si **in_array()** renvoie **true** on fait un **require** du template, sinon on fait un require du template 404.php

:warning: lorsqu'on arrive sur la page pour la première fois, aucun paramètre n'est passé en GET. PHP affichera donc une notice. Pour éviter ça, on n'exécutera le code que si la clé **$_REQUEST['page']** est définie en utilisant la fonction **isset()** .

```
if (isset($_REQUEST['page'])) {
// code à exécuter
}
```

### LE MENU

Il ne reste plus qu'à créer dans index.php un menu permettant de naviguer entre les différentes pages en passant à chaque lien un attribut **href** sous la forme :

`href='index.php?page=nom_de_la_page'`

### TEST && BUILD
Il ne vous reste plus qu'à tester votre **router** et à l'améliorer

# Enjoy

































