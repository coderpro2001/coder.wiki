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

## INTERPOLATION DES VARIABLES

Pour afficher la valeur d'une variable dans une chaîne de caractères on a 2 possibilités :

### GUILLEMETS SIMPLES ET CONCATENATION
`$maVariable = 'un coup';
echo 'Je vais aller boire' . $maVariable . ' et dormir...';`

### GUILLEMETS DOUBLES
`$maVariable = 'sous les tropiques';
echo "Et si j'allais bronzer $maVariable ?";`

Si on utilise des **""**, la variable est interprétée par PHP qui affiche alors sa valeur.
Avec des **''** PHP traitera le nom de la variable comme une chaîne de caractères.

`echo "Et si j'allais bronzer $maVariable ?";
affichera : Et si j'allais bronzer $maVariable ?`

:warning: dans le cas d'une variable faisant référence à un élément de tableau, la variable doit être entourée d' **{}**

Par exemple :

`echo "Le nom de l'utilisateur est {$user['username]}";`


***


## LES FONCTIONS - C'EST QUOI ET COMMENT ÇA MARCHE ?

Tout sur les fonctions en PHP (mais pas que) ici : [https://www.php.net/manual/fr/language.functions.php](https://www.php.net/manual/fr/language.functions.php)

Une fonction est la description d'une liste d'actions à exécuter. Ces instructions ne seront exécutées que si la fonction est **invoquée**.

Pour déclarer une fonction, on utilise le mot clé **function** suivi du nom de la fonction, puis des **()** qui contiendront les **paramètres** s'il y en a, et enfin une paire d'**{}**.
C'est entre les accolades, dans le corps de la fonction, que se trouvera le code à exécuter.

```
// déclaration d'une fonction sans paramètres

function greet() {
 echo "Hello World !";
}

// invocation de la fonction

greet();

// déclaration d'une fonction avec paramètres

function greet($name) {
echo "Hello $name";
}

// invocation de la  fonction

greet("John");
```  
On peut rendre un paramètre optionnel en lui affectant une valeur par défaut dans la déclaration de la fonction

```
function greet($name = "World") {
echo "Hello $name";
}

// invocation de la fonction sans lui passer de paramètre

greet();
// affichera Hello World

// invocation de la fonction avec paramètre

greet("John");
// affichera Hello John
```

## MISE EN PRATIQUE

### CONTRUISEZ VOTRE PROPRE GÉNÉRATEUR ALEATOIRE DE TERMES OPQUAST

Lien vers le site OPQUAST pour en savoir plus : [https://www.opquast.com/](https://www.opquast.com/)

Lien vers le glossaire : [https://www.opquast.com/certification/glossaire/](https://www.opquast.com/certification/glossaire/)

Lien vers les bonnes pratiques : [https://checklists.opquast.com/fr/qualiteweb/](https://checklists.opquast.com/fr/qualiteweb/)

### STEPS
1. Préparer la structure des dossiers et fichiers de votre projet
 
```
    dossier_racine
    │
    ├── index.php
    │
    ├── php
    │   ├── controller
    │   │  
    │   ├── model
    │   │   └── glossaire.php
    │   └── view
    │       ├── footer.php
    │       ├── header.php
    │       └── main.php
    ├── assets
    │   └── css
    │   │   └── style.css
    ├── │
        └── js
            └── app.js  
```     

2. Stocker le tableau fourni dans une variable à l'intérieur du fichier **glossaire.php**

3. Importer ce fichier dans votre index.php pour avoir accès à la variable **$glossaire** contenant le tableau

4. Dans votre fichier index.php, créer une fonction **displayRandomTerm** qui prendra en paramètre un tableau

5. Dans cette fonction, calculer la longueur du tableau et la stocker dans une variable appelée par exemple **$length**

Lien vers la doc pour la fonction count() : [https://www.php.net/manual/fr/function.count.php](https://www.php.net/manual/fr/function.count.php)

6. Générer un nombre aléatoire entre 0 (indice de départ du tableau) et sa longueur max stockée dans la variable $length

Lien vers la doc pour la fonction mt_rand() : [https://www.php.net/manual/fr/function.mt-rand](https://www.php.net/manual/fr/function.mt-rand)

7. Afficher un terme et sa définition choisis au hasard en utilisant l'index qu'on vient de générer

8. Créer un bouton permettant de recharger la page pour générer un nouveau terme aléatoire

9. Mettre un peu de style là dedans parce que franchement c'est trop laid :joy: 

# Enjoy

































