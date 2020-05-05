# JOUR 57

## LIENS

LIVESHARE

https://prod.liveshare.vsengsaas.visualstudio.com/join?7F7231AAD29DB752256D24357EC1E29B5E1C

ZOOM

https://us02web.zoom.us/j/83214921394?pwd=OWtGSFd6cEtDeFFnMFI1NUJmNUpsZz09


## QUESTIONS / NEWS 


## PLANNING DU JOUR

    09H30 - 11H00 POO 
    11H00 - 11H15 PAUSE CAFE
    11H15 - 12H00 POO / CREER UN MINI FRAMEWORK POO POUR UN CMS...
    12H30 - 13H30 PAUSE DEJEUNER
    13H30 - 15H00 PROJET CLIENT
    15H00 - 15H30 (B)DSM DAILY STANDUP MEETING ;-p
    15H30 - 15H45 PAUSE GOUTER
    15H45 - 17H30 INDIVIDUEL

## POO ET METHODES MAGIQUES


```php
<?php


// ETAPE1: DECLARATION DE LA CLASSE
class User
{
    // COLLECTIF
    // static => AU NIVEAU DE LA CLASSE
    // PROPRIETES
    // METHODES

    // INDIVIDUEL
    // => AU NIVEAU DE CHAQUE OBJET
    // PROPRIETES
    public $login       = "";   // ON DONNE UNE VALEUR PAR DEFAUT A CHAQUE PROPRIETE
    public $motdepasse  = "";

    // METHODES
    // METHODE MAGIQUE => CONSTRUCTEUR __construct
    function __construct ($param1, $param2)
    {
        // DEBUG
        echo "<h4>__construct</h4>";
        $this->login        = $param1;
        $this->motdepasse   = $param2;
    }

}

// ETAPE2: ON PEUT CREER DES OBJETS A PARTIR DE LA CLASSE (INSTANCIATION)
// $user1 = new User;                  // => PHP VA DECLENCHER L'APPEL A LA METHODE __construct
// $user1->login         = "bernard";
// $user1->motdepasse    = "1234";
// => CA FAIT PLUSIEURS LIGNES DE CODE A ECRIRE A CHAQUE FOIS
// => ON A UN MOYEN DE COMPACTER CE BLOC DE CODE...
// => METHODE MAGIQUE => CONSTRUCTEUR
$user1 = new User("bernard", "1234");                  // => PHP VA DECLENCHER L'APPEL A LA METHODE __construct

// $user2 = new User;                  // => PHP VA DECLENCHER L'APPEL A LA METHODE __construct
// $user2->login         = "julie";
// $user2->motdepasse    = "abcd";
$user2 = new User("julie", "abcd");                  // => PHP VA DECLENCHER L'APPEL A LA METHODE __construct

// AFFICHAGE
echo $user1->login; // bernard
echo $user2->login; // julie


```


    ASTUCE: UTILISER POUR LE DEBUG var_dump POUR COMPRENDRE CE QUE CHAQUE OBJET CONTIENT
    https://www.php.net/manual/fr/function.var-dump.php

    NOTE: print_r DONNE MOINS D'INFORMATIONS...

    IL Y A UNE DOUZAINE DE METHODES MAGIQUES...
    https://www.php.net/manual/fr/language.oop5.magic.php#language.oop5.magic

    => SI ON NE CONNAIT CES MECANISMES, C'EST TRES DIFFICILE DE COMPRENDRE UN CODE ORIENTE OBJET


### METHODE MAGIQUE: LE CONSTRUCTEUR


    SI ON AJOUTE UNE METHODE CONSTRUCTEUR 
        function __construct
        ...

    ALORS PHP VA APPELER AUTOMATIQUEMENT CETTE METHODE
    QUAND LE DEV CREE UN OBJET A PARTIR DE LA CLASSE AVEC new
    => SI ON COMPARE AVEC JS, C'EST UN PEU COMME UN EVENT LISTENER (SUR LE new)


    ON PEUT RAJOUTER DES PARAMETRES A LA METHODE __construct
    ET ENSUITE LES VALEURS SERONT FOURNIES A LA CREATION AVEC new

    // EXEMPLE: ON LE FAIT AVEC LA CREATION D'UN OBJET DE LA CLASSE PDO...
    $pdo = new PDO("mysql:host=localhost;dbname=madatabase;charset=utf8", "root", "");
                // PHP VA FAIRE 
                // $param1="mysql:host=localhost;dbname=madatabase;charset=utf8"
                // $param2="root"
                // $param3=""
                // __construct("mysql:host=localhost;dbname=madatabase;charset=utf8", "root", "")

    * DOCUMENTATION SUR LA CLASSE PDO ET LA METHODE __construct
    https://www.php.net/manual/fr/pdo.construct.php            


### METHODE MAGIQUE: DESTRUCTEUR __destruct

    COMPLEMENTAIRE AU CONSTRUCTEUR
    PHP VA APPELER AUTOMATIQUEMENT CETTE METHODE __destruct
    QUAND IL VA DETRUIRE LES OBJETS (EN FIN DE PROGRAMME...)
    GENERALEMENT: 
    ON NE SAIT PAS DANS QUEL ORDRE PHP VA DETRUIRE LES OBJETS...
    EVITER DE CODER DANS LE DESTRUCTEUR DES ACTIONS QUI DEPEND DE L'ORDRE DE DESTRUCTIONS DES OBJETS...

    ET LE DEVELOPPEUR PEUT DETRUIRE UN OBJET AVEC LA FONCTION unset
    (ASSEZ RARE D'EN AVOIR BESOIN...)
    https://www.php.net/manual/fr/function.unset.php


### METHODE MAGIQUE: __toString

    PERMET D'UTILISER UN OBJET COMME SI C'ETAIT UN TEXTE...

    https://www.php.net/manual/fr/language.oop5.magic.php#object.tostring






