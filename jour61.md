# JOUR 61

## LIENS

LIVESHARE

https://prod.liveshare.vsengsaas.visualstudio.com/join?EF2E7DC511CC6EE5A6764F34CA92750F47E2

ZOOM

https://us02web.zoom.us/j/85660331219?pwd=cEM2ZEhNRnNqTnhpVlZSSDVscVBXZz09



## QUESTIONS / NEWS

EXOS POO
PROJET CLIENT
AUTRES ?

## PLANNING DE LE JOURNEE

    09H30 - 11H00 CMS POO LOGIN / ADMIN PROTEGE
    11H00 - 11H15 PAUSE CAFE
    11H15 - 12H30 CMS POO LOGIN / ADMIN PROTEGE
    12H30 - 13H30 PAUSE DEJEUNER
    13H30 - 15H00 PROJET CLIENT
    15H00 - 15H30 (B)DSM    Daily Standup Meeting
    15H30 - 15H45 PAUSE GOUTER
    15H45 - 17H30 INDIVIDUEL

## NO INDEX, NO FOLLOW

    ON PEUT RAJOUTER UNE INSTRUCTION POUR BLOQUER LE REFERENCEMENT...

    http://robots-txt.com/meta-robots/

    <!-- INSTRUCTION POUR QUE LES MOTEURS DE RECHERCHE NE REFERENCENT CETTE PAGE -->
    <meta name="robots" content="noindex, nofollow">


## SESSION STORAGE ET LOCAL STORAGE

    sessionStorage: LE NAVIGATEUR DETRUIT LES INFOS A LA FERMETURE DU NAVIGATEUR
    localStorage: LE NAVIGATEUR GARDE LES INFOS MEME APRES LA FERMETURE DU NAVIGATEUR

    https://developer.mozilla.org/fr/docs/Web/API/Window/sessionStorage



## TOKEN, JETONS/CLE POUR LES API, COOKIES DE SESSION

    AU LIEU DE REVERIFIER LES LOGINS A CHAQUE ACTION
    ON FOURNIT UN "BADGE" QUI PERMET D'ACCREDITER LES ACTIONS
    MAIS SI CE BADGE SE FAIT VOLER (MAN IN THE MIDDLE, RESEAU NON SECURISE, etc...)

    => UN HACKER PEUT USURPER UNE IDENTITE

    => IL FAUT RAJOUTER PLUS DE SECURITE
        (DUREE DE VIE LIMITEE POUR LE BADGE...)    


## COOKIE DE SESSION ET SESSIONS SUR LE SERVEUR

    METHODE HISTORIQUE POUR GERER LES SESSIONS UTILISATEURS...
    ACTUELLEMENT LA TENDANCE EST REDUIRE L'UTILISATION DES COOKIES...


## SCENARIO DEVELOPPEUR JUNIOR

    MISSION: RAJOUTER A COTE DU FORMULAIRE DE LOGIN
                UN FORMULAIRE D'INSCRIPTION



## ADMINER


    https://www.adminer.org/

    PLUS SIMPLE QUE PHPMYADMIN
    TIENT EN UN SEUL FICHIER .php => COOL ;-p

    (POSSIBILITES DE CHANGER LE CSS AVEC DES THEMES...)

## EXOS POO

### EXO1

    CREER UN FICHIER poo-exo1.php
    POUR COMPLETER LE CODE...
    (ATTENTION: VOUS NE DEVEZ PAS MODIFIER LE CODE APRES LA LIGNE "CODE NON MODIFIABLE")

```php
<?php
// AJOUTER LE CODE POUR AFFICHER coucou

// ... AJOUTER VOTRE CODE DIRECTEMENT ICI ...


// CODE NON MODIFIABLE 
// (LAISSER CE CODE TEL QUEL SINON TU PAIES UNE AMENDE...)
$objet = new Exo1;

```


### EXO2

    CREER UN FICHIER poo-exo2.php
    POUR COMPLETER LE CODE...
    (ATTENTION: VOUS NE DEVEZ PAS MODIFIER LE CODE APRES LA LIGNE "CODE NON MODIFIABLE")
    
```php
<?php
// AJOUTER LE CODE POO POUR AFFICHER
/*
(header)
(section)
(footer)
*/

// ... AJOUTER VOTRE CODE DIRECTEMENT ICI ...


// CODE NON MODIFIABLE 
// (LAISSER CE CODE TEL QUEL SINON TU PAIES UNE AMENDE...)
// CODE NON MODIFIABLE
$objetHeader    = new Header;
$objetSection   = new Section;
$objetFooter    = new Footer;

```

### EXO3

    CREER UN FICHIER poo-exo3.php
    POUR COMPLETER LE CODE...
    (ATTENTION: VOUS NE DEVEZ PAS MODIFIER LE CODE APRES LA LIGNE "CODE NON MODIFIABLE")
    
```php
<?php
// AJOUTER LE CODE MANQUANT EN POO
// POUR AFFICHER
// (header)
// (LE CONTENU DE MA PAGE)
// (footer)

// ... AJOUTER VOTRE CODE DIRECTEMENT ICI ...

// CODE NON MODIFIABLE
$objetPage = new Page;                              
$objetPage->setContenu("LE CONTENU DE MA PAGE");    
$objetPage->afficher();                             


```

### EXO4

    CREER UN FICHIER poo-exo4.php
    POUR COMPLETER LE CODE...
    (ATTENTION: VOUS NE DEVEZ PAS MODIFIER LE CODE APRES LA LIGNE "CODE NON MODIFIABLE")
    
```php
<?php

// AJOUTER LE CODE MANQUANT EN POO
// POUR AFFICHER
/*

(header)
(SECTION1)
(SECTION2)
(SECTION3)
(footer)

*/

// ... AJOUTER VOTRE CODE DIRECTEMENT ICI ...

// CODE NON MODIFIABLE
$objetPage = new Page;                     
$objetPage->ajouterContenu("SECTION1");
$objetPage->ajouterContenu("SECTION2");
$objetPage->ajouterContenu("SECTION3");
$objetPage->afficherListe();

```

### EXO5

    CREER UN FICHIER poo-exo5.php
    POUR COMPLETER LE CODE...
    (ATTENTION: VOUS NE DEVEZ PAS MODIFIER LE CODE APRES LA LIGNE "CODE NON MODIFIABLE")
    
```php
<?php
// AJOUTER LE CODE MANQUANT EN POO
// POUR AFFICHER
/*
(CODE DU HEADER)
(CODE DE LA SECTION1)
(CODE DE LA SECTION2)
(CODE DU FOOTER)
*/

// ... AJOUTER VOTRE CODE DIRECTEMENT ICI ...

// CODE NON MODIFIABLE
$objet1 = new PageV2;
$objet1->ajouter("header", "(CODE DU HEADER)");

$objet2 = new PageV2;
$objet2->ajouter("footer", "(CODE DU FOOTER)");

$objet3 = new PageV2;
$objet3->ajouter("section1", "(CODE DE LA SECTION1)");

$objet4 = new PageV2;
$objet4->ajouter("section2", "(CODE DE LA SECTION2)");

$objet5 = new PageV2;
$objet5->afficherTab(["header", "section1", "section2", "footer"]);


```

### EXO6

    CREER UN FICHIER poo-exo6.php
    POUR COMPLETER LE CODE...
    (ATTENTION: VOUS NE DEVEZ PAS MODIFIER LE CODE APRES LA LIGNE "CODE NON MODIFIABLE")
    
```php
<?php
// AJOUTER LE CODE MANQUANT EN POO
// POUR AFFICHER
/*
<header>
    <h1>TITRE1</h1>
</header>
<main>
    <section>
        CONTENU DE MA SECTION
    </section>
</main>
<footer>
    TOUS DROITS RESERVES
</footer>
*/

// ... AJOUTER VOTRE CODE DIRECTEMENT ICI ...


// CODE NON MODIFIABLE
new Info("h1",      "TITRE1");
new Info("section", "CONTENU DE MA SECTION");
new Info("footer",  "TOUS DROITS RESERVES");

$header = new Header;
$main   = new Main;
$footer = new Footer;

echo
<<<CODEHTML

$header
$main
$footer

CODEHTML;

```

### EXO7

    CREER UN FICHIER poo-exo7.php
    POUR COMPLETER LE CODE...
    (ATTENTION: VOUS NE DEVEZ PAS MODIFIER LE CODE APRES LA LIGNE "CODE NON MODIFIABLE")
    
```php
<?php
// AJOUTER LE CODE MANQUANT EN POO
// POUR AFFICHER
/*
<header>
    <h1>TITRE1</h1>
    <nav>
        <ul>
            <li><a href="index.php">accueil</a></li>
            <li><a href="galerie.php">galerie</a></li>
            <li><a href="contact.php">contact</a></li>
        </ul>
    </nav>
</header>
<main>
    <section>
        CONTENU DE MA SECTION1
    </section>
    <section>
        CONTENU DE MA SECTION2
    </section>
</main>
<footer>
    TOUS DROITS RESERVES
</footer>
*/


// ... AJOUTER VOTRE CODE DIRECTEMENT ICI ...

// CODE NON MODIFIABLE
new Info("h1",       "TITRE1");
new Info("section1", "CONTENU DE MA SECTION1");
new Info("section2", "CONTENU DE MA SECTION2");
new Info("section3", "CONTENU DE MA SECTION3");
new Info("footer",   "TOUS DROITS RESERVES");

new Menu("accueil", "index.php");
new Menu("actus",   "actus.php");
new Menu("galerie", "galerie.php");
new Menu("contact", "contact.php");

$header     = new Header;
$main       = new MainMulti;
$footer     = new Footer;

$main->ajouter("section1");
$main->ajouter("section2");
$main->ajouter("section3");

echo
<<<CODEHTML

<!doctype html>
<html>
    <head>
        <meta charset="utf-8">
        <title>mon title</title>
        <link rel="stylesheet" href="css/style.css">
    </head>
    <body>
$header
$main
$footer
    </body>
</html>

CODEHTML;

```

### EXO8

    CREER UN FICHIER poo-exo8.php
    POUR COMPLETER LE CODE...
    (ATTENTION: VOUS NE DEVEZ PAS MODIFIER LE CODE APRES LA LIGNE "CODE NON MODIFIABLE")
    
```php
<?php
// AJOUTER LE CODE MANQUANT EN POO
// POUR AFFICHER
/*
<header>
    <h1>TITRE1</h1>
    <nav>
        <ul>
            <li><a href="index.php">accueil</a></li>
            <li><a href="galerie.php">galerie</a></li>
            <li><a href="contact.php">contact</a></li>
        </ul>
    </nav>
</header>
<main>
    <section>
        <h2>TITRE DE LA SECTION1</h2>
        <div class="container">
            <div>
                BLOC1
            </div>
            <div>
                BLOC2
            </div>
        </div>
    </section>
    <section>
        <h2>TITRE DE LA SECTION2</h2>
        <div class="container">
            <div>
                BLOC3
            </div>
            <div>
                BLOC4
            </div>
            <div>
                BLOC5
            </div>
        </div>
    </section>
</main>
<footer>
    TOUS DROITS RESERVES
</footer>
*/

// ... AJOUTER VOTRE CODE DIRECTEMENT ICI ...


// CODE NON MODIFIABLE
$header     = new Header;
$main       = new MainV2;
$footer     = new Footer;


new Info("h1",      "TITRE1");
new Info("footer",  "TOUS DROITS RESERVES");

new Info("section1", "TITRE DE MA SECTION1");
new Info("section2", "TITRE DE MA SECTION2");

new Info("bloc1",   "BLOC1");
new Info("bloc2",   "BLOC2");
new Info("bloc3",   "BLOC3");
new Info("bloc4",   "BLOC4");
new Info("bloc5",   "BLOC5");

new Menu("accueil", "index.php");
new Menu("galerie", "galerie.php");
new Menu("contact", "contact.php");



$main->ajouterBloc("section1", ["bloc1", "bloc2"]);
$main->ajouterBloc("section2", ["bloc3", "bloc4", "bloc5"]);


echo
<<<CODEHTML

$header
$main
$footer

CODEHTML;

```

### EXO9

    CREER UN FICHIER poo-exo9.php
    POUR COMPLETER LE CODE...
    (ATTENTION: VOUS NE DEVEZ PAS MODIFIER LE CODE APRES LA LIGNE "CODE NON MODIFIABLE")
    
```php
<?php

// AJOUTER LE CODE MANQUANT EN POO
// POUR AFFICHER
/*
<header>
    <h1>TITRE1</h1>
    <nav>
        <ul>
            <li><a href="index.php">accueil</a></li>
            <li><a href="galerie.php">galerie</a></li>
            <li><a href="contact.php">contact</a></li>
        </ul>
    </nav>
</header>
<main>
    <section>
        <h2>TITRE DE LA SECTION1</h2>
        <div class="container">
            <div>
                BLOC1
            </div>
            <div>
                BLOC2
            </div>
        </div>
    </section>
    <section>
        <h2>TITRE DE LA SECTION2</h2>
        <div class="container">
            <div>
                BLOC3
            </div>
            <div>
                BLOC4
            </div>
            <div>
                BLOC5
            </div>
        </div>
    </section>
</main>
<footer>
    TOUS DROITS RESERVES
</footer>
*/


// ... AJOUTER VOTRE CODE DIRECTEMENT ICI ...


// CODE NON MODIFIABLE
$page     = new PageMax;

$page
    ->ajouterInfo("h1",         "TITRE1")
    ->ajouterInfo("footer",     "TOUS DROITS RESERVES")
    ->ajouterInfo("section1",   "TITRE DE MA SECTION1")
    ->ajouterInfo("section2",   "TITRE DE MA SECTION2")
    ->ajouterInfo("bloc1",      "BLOC1")
    ->ajouterInfo("bloc2",      "BLOC2")
    ->ajouterInfo("bloc3",      "BLOC3")
    ->ajouterInfo("bloc4",      "BLOC4")
    ->ajouterInfo("bloc5",      "BLOC5")

    ->ajouterMenu("accueil",    "index.php")
    ->ajouterMenu("galerie",    "galerie.php")
    ->ajouterMenu("contact",    "contact.php")

    ->ajouterBloc("section1",   ["bloc1", "bloc2"])
    ->ajouterBloc("section2",   ["bloc3", "bloc4", "bloc5"])

    ->afficherHTML();

```

### EXO10

    CREER UN FICHIER poo-exo10.php
    POUR COMPLETER LE CODE...
    (ATTENTION: VOUS NE DEVEZ PAS MODIFIER LE CODE APRES LA LIGNE "CODE NON MODIFIABLE")


```php
<?php

// AJOUTER LE CODE MANQUANT EN POO
// POUR AFFICHER
/*

(avant)
(mon contenu)
(apres)

*/


// ... AJOUTER VOTRE CODE DIRECTEMENT ICI ...


// NE PAS MODIFIER LE CODE SUIVANT
// A LA SYMFONY...
// https://symfony.com/doc/current/page_creation.html

class Response
{
    // PROPRIETES
    protected $contenu;

    // METHODES
    function __construct($contenu)
    {
        $this->contenu = $contenu;
    }

    function afficherHTML()
    {
        echo "(avant)";
        echo $this->contenu;
        echo "(apres)";
    }
}


$objetController    = new Controller;
$objetResponse      = $objetController->gererPage();
$objetResponse->afficherHTML();

```


### EXO11

    CREER UN FICHIER poo-exo11.php
    POUR COMPLETER LE CODE...
    (ATTENTION: VOUS NE DEVEZ PAS MODIFIER LE CODE APRES LA LIGNE "CODE NON MODIFIABLE")


```php
<?php

// AJOUTER LE CODE MANQUANT EN POO
// POUR AFFICHER
/*

(header)
(mon contenu)
(footer)

*/


// ... AJOUTER VOTRE CODE DIRECTEMENT ICI ...


// NE PAS MODIFIER LE CODE SUIVANT
class View
{
    // METHODES
    function afficherContenu()
    {
        echo "(header)";
        echo $this->lireContenu();
        echo "(footer)";
    }

    function lireContenu()
    {
        return "coucou";
    }
}

$objet = new MaView;
$objet->afficherContenu();

```


### EXO12

    CREER UN FICHIER poo-exo12.php
    POUR COMPLETER LE CODE...
    (ATTENTION: VOUS NE DEVEZ PAS MODIFIER LE CODE APRES LA LIGNE "CODE NON MODIFIABLE")


```php
<?php

// AJOUTER LE CODE MANQUANT EN POO
// POUR AFFICHER
/*

(codeA)
(codeB)
(codeC)

(D,E,F)

*/


// ... AJOUTER VOTRE CODE DIRECTEMENT ICI ...


// NE PAS MODIFIER LE CODE SUIVANT

$tabObjet =
    [
        new MaClasseA("codeA", "D"),
        new MaClasseB("codeB", "E"),
        new MaClasseC("codeC", "F"),
    ];

foreach ($tabObjet as $objet) {
    $objet->afficherCode();
}

```

### EXO13

    CREER UN FICHIER poo-exo13.php
    POUR COMPLETER LE CODE...
    (ATTENTION: VOUS NE DEVEZ PAS MODIFIER LE CODE APRES LA LIGNE "CODE NON MODIFIABLE")


```php
<?php

// AJOUTER LE CODE MANQUANT EN POO
// POUR AFFICHER
/*
<!doctype html>
<html>
    <head>
        <meta charset="utf-8">
        <title>titre1</title>

        <link href="style1.css">
        <link href="style2.css">
    </head>
    <body>
        <main>
            <section>
                CONTENU1
            </section>
            <section>
                CONTENU2
            </section>
        </main>
        <script src="script1.js"></script>
        <script src="script2.js"></script>
    </body>
</html>
*/

// ... AJOUTER VOTRE CODE DIRECTEMENT ICI ...


// NE PAS MODIFIER LE CODE SUIVANT
class Page
{
    // METHODES
    function afficherHTML()
    {
        $htmlHead    = $this->creerCodeHead();
        $htmlMain    = $this->creerCodeMain();
        $htmlFooter  = $this->creerCodeFooter();

        echo
            <<<CODEHTML

<!doctype html>
<html>
    <head>
        <meta charset="utf-8">
        <title>titre1</title>

        $htmlHead
    </head>
    <body>
    
        <main>
            $htmlSection
        </main>
        
        $htmlFooter
    </body>
</html>

CODEHTML;
    }
}

$code1 = new Code("CONTENU1", "style1.css", "script1.js");
$code2 = new Code("CONTENU2", "style2.css", "script2.js");

$objet = new MaPage;
$objet->ajouterCode([$code1, $code2]);
$objet->afficherHTML();


```

### EXO14

    CREER UN FICHIER poo-exo14.php
    POUR COMPLETER LE CODE...
    (ATTENTION: VOUS NE DEVEZ PAS MODIFIER LE CODE APRES LA LIGNE "CODE NON MODIFIABLE")


```php
<?php

// AJOUTER LE CODE MANQUANT EN POO
// POUR AFFICHER
/*
(bout1)
(bout2)
(bout3)

*/

// ... AJOUTER VOTRE CODE DIRECTEMENT ICI ...

// NE PAS MODIFIER LE CODE SUIVANT

interface MonContrat
{
    function afficher ();
}

class MaPage
    extends PageParent,
    implements MonContrat
{
    protected $header;
    protected $body;
    protected $footer;
    
    function __construct ($header, $body, $footer)
    {
        $this->header   = $header;
        $this->body     = $body;
        $this->footer   = $footer;
    }
    
}

$header = new Header("bout1");
$body   = new Body("bout2");
$footer = new Footer("bout3");

$objet = new MaPage($header, $body, $footer);

$objet->afficher();

```

### EXO15

    CREER UN FICHIER poo-exo15.php
    POUR COMPLETER LE CODE...
    (ATTENTION: VOUS NE DEVEZ PAS MODIFIER LE CODE APRES LA LIGNE "CODE NON MODIFIABLE")


```php
<?php

// AJOUTER LE CODE MANQUANT EN POO
// POUR AFFICHER
/*

(avant)
MON CONTENU
(apres)

*/

// AJOUTER VOTRE CODE ICI

// NE PAS MODIFIER LE CODE SUIVANT

interface MonContrat
{
    function faireA();
    function faireB();
    function faireC();
}

trait Bout2
{
    protected $contenu;
}

class FaitTout
    implements MonContrat
{
    use Bout1, Bout2, Bout3;

    function __construct($contenu)
    {
        $this->contenu = $this->filtrer($contenu);
    }
}

$objet = new FaitTout("mon contenu");
$objet->faireA();

```

## Daily Standup Meeting (DSM)

    * PODOLOGUE
        https://podologue.coderpro.fr
        https://podologue.coderpro.fr/wp-admin/
        CONTACT/RESERVATION ***
        ----------
        baptiste
        frank
        yacine
        melodie

    * POLAR
        https://sangpoursang-polar.coderpro.fr
        https://sangpoursang-polar.coderpro.fr/wp-admin/
        BLOG ***
        ----------
        guillaume
        zakaria
        mohamed
        (GERARD EN GUEST STAR...)        

    * FERME
        https://ferme.coderpro.fr
        https://ferme.coderpro.fr/wp-admin/
        ECOMMERCE ****
        ----------
        hussein
        virginie
        yvan
        sadadine

    * ASSOCIATION APPRENDRE
        https://apprendre.coderpro.fr
        https://apprendre.coderpro.fr/wp-admin/
        SITE VITRINE / CONTACT ***
        ----------
        neslihan
        ismael Al
        ismael Ay
        merve

    * LOCATION BATEAU
        https://seaboat.coderpro.fr
        https://seaboat.coderpro.fr/wp-admin/
        RESERVATION ****
        ----------
        pierre guillaume
        isabelle
        fahad
        claude

    * BOUTIQUE BEBE
        + site créé
        https://aupaysdange.coderpro.fr
        https://aupaysdange.coderpro.fr/wp-admin/
        ECOMMERCE ****
        ----------
        jafor
        ange
        maxime


## PUBLICITE ADSENSE

    GAGNER DE L'ARGENT EN AFFICHANT DES PANNEAUX PUBLICITAIRES SUR SON SITE
    
    https://www.google.com/intl/fr_fr/adsense/start/
