## JOUR 11

## LIEN LIVE SHARE VENDREDI

    NOUVEAU LIEN POUR CE MATIN : 

[https://prod.liveshare.vsengsaas.visualstudio.com/join?0148EB5026E2B60B9C26CD8C7F9449EE5A84](https://prod.liveshare.vsengsaas.visualstudio.com/join?0148EB5026E2B60B9C26CD8C7F9449EE5A84)






## RESUME EPISODE PRECEDENT
1. Variables VS constantes  
2. Interpolation de variables    
2. Fonctions et paramètres   
3. Mise en pratique  

## VARIABLES VS CONSTANTES

Lien vers la doc PHP.net : [https://www.php.net/manual/fr/language.constants.php](https://www.php.net/manual/fr/language.constants.php)

Une constante est une variable particulière dont la valeur une fois définie ne peut pas être modifiée.
Si vous essayer d'affecter une nouvelle valeur à une constante existante, PHP vous affichera un message d'erreur et provoquera l'arrêt de votre script.

Contrairement aux variables classiques, les constantes ne sont pas précédées d'un **$**, et par convention elles s'écrivent en majuscules :

Par exemple : USER_NAME, API_KEY, ENDPOINT, ...

Le nom d'une constante ne peut commencer que par un **_** ou une lettre

### CAS D'UTILISATION
On utilise des constantes lorsqu'on sait que certaines valeurs seront fixées une fois pour toute et ne seront pas modifiées **pendant l'exécution du script**.

Par ex : identifiants de connexion à une base de données, clé d'API, variables globales d'exécution d'un script, ...

### DEFINITION D'UNE CONSTANTE

En utilisant la fonction define('NOM_DE_LA_CONSTANTE', 'VALEUR') :
`define('DOMAIN_NAME', 'example.com');`

En utilisant le mot clé **const** (depuis PHP 5.3) :
`const DOMAIN_NAME = 'example.com';`

Une ressource ici sur les différences entre les 2 méthodes : [https://www.tutorialspoint.com/compare-define-vs-const-in-php](https://www.tutorialspoint.com/compare-define-vs-const-in-php)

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

































