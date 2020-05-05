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
    11H15 - 12H00 POO
    12H30 - 13H30 PAUSE DEJEUNER
    13H30 - 15H00 PROJET CLIENT
    15H00 - 15H30 (B)DSM DAILY STANDUP MEETING ;-p
    15H30 - 15H45 PAUSE GOUTER
    15H45 - 17H30 INDIVIDUEL


## EQUIPE PROJETS

    * PODOLOGUE
        + site créé
        https://podologue.coderpro.fr
        https://podologue.coderpro.fr/wp-admin/
        CONTACT/RESERVATION ***
        ----------
        baptiste
        frank
        yacine
        melodie

    * POLAR
        + site créé
        https://sangpoursang-polar.coderpro.fr
        https://sangpoursang-polar.coderpro.fr/wp-admin/
        BLOG ***
        ----------
        guillaume
        zakaria
        mohamed

    * FERME
        + site créé
        https://ferme.coderpro.fr
        https://ferme.coderpro.fr/wp-admin/
        ECOMMERCE ****
        ----------
        hussein
        virginie
        yvan
        sadadine

    * ASSOCIATION APPRENDRE
        + site créé
        https://apprendre.coderpro.fr
        https://apprendre.coderpro.fr/wp-admin/
        SITE VITRINE / CONTACT ***
        ----------
        neslihan
        ismael Al
        ismael Ay
        merve

    * LOCATION SEABOAT
        + site créé
        https://seaboat.coderpro.fr
        https://seaboat.coderpro.fr/wp-admin/
        RESERVATION ****
        ----------
        pierre guillaume
        isabelle
        fahad
        claude

    * BOUTIQUE AU PAYS D'ANGE
        + site créé
        https://aupaysdange.coderpro.fr
        https://aupaysdange.coderpro.fr/wp-admin/
        ECOMMERCE ****
        ----------
        jafor
        ange
        maxime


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



## VISIBILITE: public, protected et private

    https://www.php.net/manual/fr/language.oop5.visibility.php


```php

<?php

class User
{
    // propriétés
    public $login       = "";
    public $motdepasse  = "";

    // méthodes
}


// SI UNE PROPRIETE EST public, 
// ALORS JE PEUX LIRE ET ECRIRE 
// DANS CETTE PROPRIETE EN DEHORS DES METHODES DE LA CLASSE

$user1 = new User;
// ICI ON EST A L'EXTERIEUR DES METHODES DE LA CLASSE User
// ON PEUT LIRE ET ECRIRE LES VALEURS DES PROPRIETES public
$user1->login = "paul";     // ECRITURE: JE STOCKE UNE VALEUR DANS LA PROPRIETE

echo $user1->login;         // LECTURE: JE PEUX ACCEDER A LA VALEUR DANS LA PROPRIETE

```

## METHODES GETTERS ET SETTERS

    LES ARCHITECTES LOGICIELS RECOMMENDENT DE NE JAMAIS CREER DE PROPRIETES public
    => MAIS ALORS COMMENT ON FAIT SI ON VEUT LIRE/ECRIRE DANS SES PROPRIETES DE L'EXTERIEUR ???
    => COMME LES PROPRIETES NE SONT PAS public
    => BLOQUE L'ACCES DIRECT AUX PROPRIETES protected OU private
    ON VA OBLIGER LES DEV EXTERNES A PASSER PAR DES METHODES POUR ACCEDER A CES PROPRIETES

    MOTIVATION DES ARCHITECTES LOGICIEL:
    CETTE SOLUTION PERMET DE RAJOUTER DU CODE DE SECURITE DANS LES METHODES GETTERS ET SETTERS

    MALHEUREUSEMENT: 
    DANS LA REALITE, DANS 99% DES CAS, 
    LES DEVS NE RAJOUTENT JAMAIS DE CODE DE SECURITE DANS LES GETTERS ET LES SETTERS

    ON ABOUTIT A UNE SITUATION ABERRANTE :-/

    DANS LES AUTRES LANGAGES AVEC COMPILATION (C++, JAVA, OBJECTIVE-C, etc...)
    => LE COMPILATEUR SAIT QUE CA NE SERT A RIEN ET MEME CELA NUIT AUX PERFORMANCES DU PROGRAMME
    => LE COMPILATEUR VA DEFAIRE CE CODE ET REPASSER EN VISIBILITE public ?!


    DANS LE MONDE PHP, UN FRAMEWORK COMME Symfony 
    ESSAIE DE SUIVRE AU MAXIMUM LES RECOMMENDATIONS DES ARCHITECTES LOGICIELS
    => DANS LE CODE DE Symfony 
        VOUS ALLEZ DEVOIR CREER DES CLASSES 
        AVEC DES PROPRIETES protected OU private
        ET DES METHODES GETTERS ET SETTERS

    AVEC Laravel, ON SE PREND MOINS LE CHOUX ;-p
    => PLUS ORIENTE PRATIQUE POUR LE DEV

    NOTE: DANS LES OUTILS POUR DEVELOPPEURS... 
    ON A DES GENERATEURS DE GETTERS ET SETTERS
    IL SUFFIT POUR LE DEV DE CREER LA PROPRIETE 
    ET L'OUTIL AJOUTE LES METHODES GETTERS ET SETTERS


```php

<?php

class User
{
    // propriété => protected OU private
    protected $login        = "valeur par défaut";
    protected $motdepasse   = "password par défaut";

    // méthodes GETTER et SETTER
    // GETTER => LECTURE
    public function getLogin ()
    {
        // Y'A PAS DE SECURITE EN PLUS :-/
        return $this->login;
    }

    // SETTER => ECRITURE
    public function setLogin ($param)
    {
        // Y'A PAS DE SECURITE EN PLUS :-/
        $this->login = $param;
    }

    public function getMotdepasse ()
    {
        // IL FAUDRAIT AJOUTER DE LA SECURITE
        // EXEMPLE: ON NE DEVRAIT JAMAIS AFFICHER LE MOT DE PASSE DE L'UTILISATEUR
        // MAIS UNE VERSION HASHE
        $hash = md5($this->motdepasse);
        return $hash;
    }

    public function setMotdepasse ($param)
    {
        // IL FAUDRAIT AJOUTER DE LA SECURITE
        if (mb_strlen($param) < 8)
        {
            // ERREUR
        }
        else
        {
            // SI TOUTES LES VALIDATIONS SONT OK ALORS ON CHANGE LA VALEUR
            $this->motdepasse = $param;
        }
    }
}


$user1 = new User;
// blocage de l'accès direct car protected
// echo $user1->login;
// ok car la méthode est public
echo $user1->getLogin();

echo "<hr>";

// $user1->login = "une nouvelle valeur";
$user1->setLogin("une nouvelle valeur");
echo $user1->getLogin();

```


### METHODES ET VISIBILITE

    PAR DEFAUT SI ON NE PRECISE RIEN, UNE METHODE EST EN VISIBILITE public
    MAIS ON PEUT AUSSI DONNER UNE VISIBILITE protected OU private AUX METHODES



## CONSEILS METHODO AGILE

    https://agiliste.fr/introduction-methodes-agiles/

    * Les individus et leurs interactions plus que les processus et les outils

    * Des logiciels opérationnels plus qu’une documentation exhaustive

    * La collaboration avec les clients plus que la négociation contractuel

    * L’adaptation au changement plus que le suivi d’un plan

    EN PRATIQUE:

    * CONSIDERER LE CLIENT COMME UN MEMBRE DE L'EQUIPE
        => BESOIN DE GARDER UN CONTACT REGULIER AVEC LE CLIENT
        => FAIRE UN RDV AVEC CLIENT CHAQUE SEMAINE

    * CONSEILS SCRUM POUR LE PLANNING DE DEVELOPPEMENT
        => DEFINIR DES "SPRINTS" DE 2 OU 3 SEMAINES
        => DECOUPER LE PLANNING EN ETAPES
        => DEFINIR LES OBJECTIFS EN TERME DE SITE OPERATIONNEL (EN LIGNE)
        => DEVELOPPER SUR DES CYCLES DE 2/3 SEMAINES
        => POUR METTRE UNE NOUVELLE VERSION DU SITE EN LIGNE AVEC DE NOUVELLES FONCTIONNALITES
