# JOUR 55

## LIENS

LIVESHARE

https://prod.liveshare.vsengsaas.visualstudio.com/join?3311BAD416EB0EDE22684C3E1DE2AA823A9B

ZOOM

https://us02web.zoom.us/j/86380215371?pwd=NnhDd0Nob3FMSlVpVTBBQjV5RUY4Zz09

## QUESTIONS / NEWS


### WORDPRESS ET LINUX


    (AVANT DE DEMARRER L'INSTALLATION DANS LE NAVIGATEUR...)
    BIEN CHANGER LES DROITS DE TOUS DOSSIERS ET FICHIERS DE VOTRE DOSSIER wordpress
    POUR DONNER TOUS LES DROITS EN ECRITURE A TOUT LE MONDE

    ET ENSUITE, AJOUTER UNE LIGNE DANS LE FICHIER wp-config.php

```php

// ON PEUT RAJOUTER DES PARAMETRAGES EN PLUS
define( 'FS_METHOD', 'direct' );

/* C’est tout, ne touchez pas à ce qui suit ! Bonne publication. */

```

    https://wordpress.org/support/article/editing-wp-config-php/

    (ASTUCE: ET AUSSI CHERCHER SUR INTERNET LE MESSAGE D'ERREUR... Ftp credentials...)

    https://korben.info/mettre-bonnes-permissions-a-wordpress-pouvoir-faire-mises-a-jour.html


## EQUIPE PROJETS

    * PODOLOGUE
        https://???.coderpro.fr
        CONTACT/RESERVATION ***
        ----------
        baptiste
        frank
        yacine
        melodie

    * POLAR
        https://???.coderpro.fr
        BLOG ***
        ----------
        guillaume
        zakaria
        mohamed
        (GERARD EN GUEST STAR...)        

    * FERME 
        https://ferme.coderpro.fr
        ECOMMERCE ****
        ----------
        hussein
        virginie
        yvan
        sadadine

    * ASSOCIATION APPRENDRE
        https://???.coderpro.fr
        SITE VITRINE / CONTACT ***
        ----------
        neslihan
        ismael Al
        ismael Ay
        merve

    * LOCATION BATEAU
        https://seaboat.coderpro.fr
        RESERVATION ****
        ----------
        pierre guillaume
        isabelle
        fahad
        claude

    * BOUTIQUE BEBE
        https://???.coderpro.fr
        ECOMMERCE ****
        ----------
        jafor
        ange
        maxime


### PROGRAMME DE LA JOURNEE

    09H30 - 11H00 POO this
    11H00 - 11H15 PAUSE CAFE
    11H15 - 12H30 VueJS et SEO
    12H30 - 13H30 PAUSE DEJEUNER
    13H30 - 15H30 INDIVIDUEL
    15H30 - 15H45 PAUSE GOUTER
    15H45 - 17H30 INDIVIDUEL / PROJET CLIENT ?

    SITE CODERPRO.FR EN SOUS DOMAINE POUR VOTRE PROJET CLIENT
    ferme.coderpro.fr
    ...


    CMS:                WORDPRESS+(DIVI)+WOOCOMMERCE (+THEME ENFANT)
    FRAMEWORK FRONT:    EXERCICES SUR VUEJS
    POO                 this
    LEVEL4:             CMS CODER DE ZERO
    FRAMEWORK BACK:     LARAVEL
    LEVEL4 PEUT ETRE UNE ETAPE INTERESSANTE POUR PREPARER L'UTILISATION DE LARAVEL

## POO (PROGRAMMATION ORIENTE OBJET ET this)

PHP APPROCHE POO PLUS TRADITIONNELLE
JS  APPROCHE UN PEU SPECIALE DE LA POO


EN PHP, ON COMMENCE A CREER UNE CLASSE

```php
<?php

// DECLARATION
class User
{
    // COLLECTIF
    // PROPRIETES static
    static $nbPied = 2;

    // METHODES STATIC DE CLASSE
    static function getNbPied ()
    {
        return User::$nbPied;
    }

    // INDIVIDUEL 
    // PROPRIETES D'OBJET
    public $login = "";

    // METHODES D'OBJET
    function getLogin ()
    {
        // https://www.php.net/manual/fr/function.var-dump.php
        var_dump($this);
        // $this REPRESENTE L'OBJET (DE LA CLASSE User) PAR LEQUEL J'AI APPELE LA METHODE

        // DANS LES METHODES D'OBJET, SI J'AI BESOIN D'UTILISER UNE PROPRIETE DE L'OBJET
        // JE PASSE PAR $this
        return $this->login;    // ATTENTION: PIEGE CLASSIQUE PAS DE $ A login
    }

}

echo "<h3>PAR CLASSE (static)</h3>";
// UTILISATION
// POUR CE QUI EST static JE PASSE PAR LA CLASSE...
// PROGRAMMATION PAR CLASSE => ASSEZ SIMILAIRE A LA PROGRAMMATION FONCTIONNELLE
echo User::getNbPied();

echo "<h3>PAR OBJET</h3>";
// POO
// JE CREE D'ABORD UN OBJET A PARTIR DE LA CLASSE (INSTANCIATION)
$user = new User;

// ET ENSUITE JE PASSE PAR L'OBJET POUR ACCEDER AUX PROPRIETES ET AUX METHODES D'OBJET
$user->login = "login13";
echo $user->getLogin();

// JE PEUX CREER UN AUTRE User
$user2 = new User;
$user2->login = "marseille13";

echo "<h3>premier user</h3>";
echo $user->getLogin();     // JE PASSE PAR L'OBJET $user POUR APPELER LA METHODE getLogin
                            // ET PHP FAIT $this = $user
echo "<h3>deuxième user</h3>";
echo $user2->getLogin();    // JE PASSE PAR L'OBJET $user2 POUR APPELER LA METHODE getLogin
                            // PHP FAIT $this = $user2

```

### EN JS, C'EST UN PEU PLUS DU BRICOLAGE (MAIS CA MARCHE...)


```js

// EN JS, C'EST PLUS SIMPLE, JE PEUX CREER UN OBJET DIRECTEMENT
var user = {};  // OBJET VIDE
// ET JE PEUX LE REMPLIR ENSUITE
user.login = "login13";

var user2 = 
{
    login: "marseille13";
};

console.log(user.login);
console.log(user2.login);



```






