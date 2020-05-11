# JOUR 59

## LIENS

LIVESHARE

https://prod.liveshare.vsengsaas.visualstudio.com/join?45D2D3B596F2C3E0888EC1A24670973E3345

ZOOM

https://us02web.zoom.us/j/89167835349?pwd=TjlPeXRLanZqblJ4YWhTYzkwZWptQT09


## QUESTIONS / NEWS 

    DECONFINEMENT ;-p

    COURS POO
    OPQUAST
    PROJET CLIENT
    CODE ZERO CMS (LEVEL4)

## PLANNING DE LA SEMAINE

    LUNDI       LH
    MARDI       LH
    MERCREDI    LH
    JEUDI       LIONEL
    VENDREDI    KARINE

## PLANNING DE LE JOURNEE

    09H30 - 11H00 COURS POO
    11H00 - 11H15 PAUSE CAFE
    11H15 - 12H30 EXERCICES POO
    12H30 - 13H30 PAUSE DEJEUNER
    13H30 - 15H30 CODE ZERO CMS EN POO
    15H30 - 15H45 PAUSE GOUTER
    15H45 - 17H30 INDIVIDUEL / PROJET CLIENT

## COURS POO

## RAPPEL: VISIBILITE public protected private


class User
{
    // PROPRIETES 
    public      $propPublic;
    protected   $propProtected;
    private     $propPrivate;

    // METHODES
    public function methodePublique ()
    {

    }

    protected function methodeProtected ()
    {

    }

    private function methodePrivate ()
    {

    }

}

## HERITAGE ENTRE CLASSES

    https://www.php.net/manual/fr/language.oop5.inheritance.php

    NOTION FONDAMENTALE EN PROGRAMMATION ORIENTE OBJET
    AVEC LES RETOURS D'EXPERIENCE, IL Y AURA UNE TECHNIQUE QUI SERA PREFEREE
    => HERITAGE vs COMPOSITION

    PROBLEMATIQUE:
    EN POO, ON CODE DANS DES CLASSES...
    ET QUAND ON A 2 CLASSES, IL SE PEUT QU'ON AIT DU CODE QUI SE REPETE/DUPLIQUE
    => DRY: DON'T REPEAT YOURSELF
    => COMMENT JE PEUX MUTUALISER DU CODE ENTRE 2 CLASSES EN POO ?

    => ON RESTE EN POO
    => IL FAUT AVOIR UNE CLASSE POUR RANGER SON CODE
    => LE CODE COMMUN SERA RANGEE DANS UNE CLASSE "PARENTE"

    LIMITE EN PHP: UNE CLASSE ENFANT NE PEUT HERITER QUE D'UNE SEULE CLASSE PARENTE


```php
<?php

// AU FINAL: php/class/MetierParent.php
// CLASSE COMMUNE => CLASSE PARENTE
// DEV1 OU DEV2 OU DEV3 ???
class MetierParent
{
    protected $nom              = "";

    public function getNom ()
    {
        return $this->nom;
    }

    public function setNom ($param)
    {
        $this->nom = $param;
    }

}

// AU FINAL: php/class/Docteur.php
// DEV 1
class Docteur                       // CLASSE ENFANT Docteur VA HERITER D'UNE CLASSE PARENTE
    extends MetierParent            // HERITAGE AVEC LA CLASSE PARENTE MetierParent
{
    protected $adresseCabinet   = "";

    public function getAdresseCabinet ()
    {
        return $this->adresseCabinet;
    }

    public function setAdresseCabinet ($param)
    {
        $this->adresseCabinet = $param;
    }

}

// AU FINAL: php/class/Astronaute.php
// DEV 2
class Astronaute                    // CLASSE ENFANT Astronaute VA HERITER D'UNE CLASSE PARENTE
    extends MetierParent            // HERITAGE AVEC LA CLASSE PARENTE MetierParent
{
    protected $dateMiseOrbite   = "";

    public function getDateMiseOrbite ()
    {
        return $this->dateMiseOrbite;
    }

    public function setDateMiseOrbite ($param)
    {
        $this->dateMiseOrbite = $param;
    }

}

```



    PAR CONTRE: ON PEUT AVOIR UNE LIGNEE DE PLUSIEURS HERITAGES

```php
<?php

    class MonGrandParent
    {

    }

    class MonParent
        extends MonGrandParent
    {

    }

    class MonEnfant
        extends MonParent
    {

    }
```


## RESUME ENTRE VISIBILITE public, protected, private

    https://www.php.net/manual/fr/language.oop5.visibility.php

    public:     ACCESSIBLE A TOUT LE MONDE (LECTURE ET ECRITURE)
    protected:  SEULEMENT ACCESSIBLE A LA CLASSE ET AUX CLASSES ENFANTS (LECTURE ET ECRITURE)
    private:    SEULEMENT ACCESSIBLE A LA CLASSE (LECTURE ET ECRITURE)


    DANS UN CONTEXTE OPEN-SOURCE, C'EST PLUS SIMPLE DE TOUT LAISSER EN public
    => LAISSE LE MAXIMUM DE LIBERTE AUX AUTRES DEV
    => LA RESPONSABILITE REPOSE SUR LES AUTRES DEV

    DANS UNE CONTEXTE TRAVAIL EN ENTREPRISE ET EN EQUIPE(S)
    => LA RESPONSABILITE VA TOMBER SUR LE DEV DE LA CLASSE
    => IL VAUT SE PROTEGER ET LIMITER L'ACCES A SON CODE
    => private:     CODE SEULEMENT POUR LE DEV DE LA CLASSE
    => protected:   CODE UTILISABLE AUSSI AUX DEVS DE CLASSES ENFANTS
    => public:      NORMALEMENT AUCUNE PROPRIETE EN public (RECOMMENDATION DES ARCHITECTES LOGICIEL...)
                        (CE SERONT DES METHODES public GETTERS ET SETTERS QUI FOURNIRONT UN "SAS" D'ACCES...)
    => public:      SEULEMENT LES METHODES ACCESSIBLES A TOUT LE MONDE...


## AUTRES DELIRES DE LA POO...

    CLASSES ABSTRAITES
    INTERFACES
    TRAITS

### CLASSES ABSTRAITES

    ON PEUT CREER DES CLASSES ABSTRAITES
    => UNE CLASSE EST ABSTRAITE SI ELLE A UNE METHODE SANS CODE... 

    => COMME IL MANQUE UN BOUT DE CODE
    => PHP VA BLOQUER LA CREATION D'OBJET SUR CETTE CLASSE
    => MAIS DONC CA NE ME SERT A RIEN 
            SI JE NE PEUX PAS CREER D'OBJET POUR UTILISER LES METHODES DE LA CLASSE ???
    => SOLUTION:
        IL FAUT CREER UNE CLASSE ENFANT 
        ET DANS LA CLASSE ENFANT, ON DONNERA LE CODE MANQUANT...

    EN PRATIQUE: 
    SI VOUS AVEZ LE CHOIX, NE PAS UTILISER CETTE TECHNIQUE...
    MAIS DANS CERTAINS FRAMEWORKS (Symfony, ...) 
    VOUS ALLEZ RENCONTRER CETTE TECHNIQUE...

```php
<?php

// ATTENTION: IL FAUT AJOUTER abstract AVANT class
abstract class MaClasseAbstraite
{
    // METHODES ABSTRAITES
    // ATTENTION: IL FAUT AJOUTER abstract AVANT CHAQUE METHODE ABSTRAITE...
    abstract public function faireAutreTravail ($param1, $param2);   // ; ET PAS {}

    // METHODES
    public function faireTravail ()
    {
        // NORMALEMENT ON ECRIT LE CODE ICI...
        echo "(...CODE DE LA METHODE...)";
    }

}
```


## SURCHARGE DES METHODES DANS LES CLASSES ENFANTS

    SI ON VEUT ETRE PLUS SYMPA, IL VAUT MIEUX NE PAS UTILISER LES CLASSES ABSTRAITES
    MAIS PREFERER LA SURCHARGE DE METHODE (OVERRIDE)
    (NOTE: EN POO ON VA ENTENDRE DE OVERRIDE OU DE OVERLOAD... ET OVERLOAS N'EXISTE PAS EN PHP...)


    PROBLEMATIQUE AVEC L'HERITAGE...
    QUE SE PASSE-T-IL SI ENTRE UNE CLASSE PARENTE ET UNE CLASSE ENFANT, ON A 2 FOIS LA MEME METHODE ?


```php
<?php

class Employe
{
    function travailler ()
    {
        echo "<h3>(Employe travailler)</h3>";
    }
}


class Developpeur
    extends Employe         // LA CLASSE ENFANT Developpeur HERITE DE LA CLASSE PARENTE Employe
{
    function travailler ()
    {
        echo "<h3>(Developpeur travailler)</h3>";
    }
}

$developpeur = new Developpeur;
$developpeur->travailler();         // QUELLE METHODE PHP VA APPELER ? CELLE DU PARENT OU CELLE DE L'ENFANT

// PHP DONNE LA PRIORITE A LA METHODE ENFANT
// (MOTIVATION: $developpeur EST CREE A PARTIR DE LA CLASSE ENFANT Developpeur...)


```


### SURCHARGE: PRATIQUE POUR AVOIR UNE METHODE GENERALE ET AJOUTER DES EXCEPTIONS



```php
<?php

class Limace
{

    public function afficherComposition ()
    {
        echo "<h3>J'ai juste un corps</h3>";
    }
}

class Escargot
    extends Limace
{
    public function afficherComposition ()
    {
        echo "<h3>J'ai un corps et aussi une coquille</h3>";
    }
}

$tabLimace = [
   new Limace,
   new Limace,
   new Escargot,
   new Limace,
];

// POUR NOUS, IL N'Y A QUE DES LIMACES...
foreach($tabLimace as $limace)
{
    // POUR TOUS LES ELEMENTS ON FAIT APPEL A LA MEME METHODE
    // MAIS SUIVANT L'OBJET ON PEUT OBTENIR UN RESULTAT DIFFERENT
    $limace->afficherComposition();
}

```

    EMPLOYES DANS UNE ENTREPRISE

```php
<?php

class Employe
{
    function travailler ()
    {
        echo "<h4>JE FAIS MES 35 HEURES...</h4>";
    }
}


$listeEmploye = [
    new Employe,
    new Employe,
    new Employe,
    new Employe,
    new Employe,
];


foreach($listeEmploye as $employe)
{
    $employe->travailler();
}

```


## COMMENT APPELER LA METHODE PARENTE SI ON A SURCHARGE CETTE METHODE DANS UNE CLASSE ENFANT


    https://www.php.net/manual/fr/language.oop5.paamayim-nekudotayim.php

```php
<?php

class Employe
{
    function travailler ()
    {
        echo "<h4>JE FAIS MES 35 HEURES...</h4>";
    }
}


class Testeur
    extends Employe
{
    function travailler ()
    {
        // SI ON VEUT FAIRE APPEL A LA METHODE DANS LA CLASSE PARENTE
        parent::travailler();
        echo "<h4>JE FAIS MES TESTS...</h4>";
    }
    
}

```

    PAR DEFAUT: LA METHODE ENFANT REMPLACE LA METHODE PARENT, 
        MAIS JE PEUX DECIDER D'APPELER AUSSI LA METHODE PARENT AVEC parent::


## INTERFACES


    UNE INTERFACE DEFINIT SEULEMENT DES METHODES SANS CODE (SANS CORPS...)

    https://www.php.net/manual/fr/language.oop5.interfaces.php


    => A QUOI CA SERT SI IL N'Y A PAS DE CODE ???
    => UNE INTERFACE EST UN CONTRAT ENTRE DEVELOPPEURS

```
<?php

// CLASSE ABSTRAITE => CLASSE INCOMPLETE
// ON A QUAND MEME DU CODE MAIS IL MANQUE UN BOUT
abstract class MaClasseAbstraite
{
    asbtract function faireAbstract ();

    public function faireTravail()
    {
        echo "(LE CODE QUI VA BIEN)";
    }
}

// IL N'Y A AUCUN CODE DANS UNE INTERFACE
// ATTENTION: ON UTILISE interface ET PAS class
interface MonInterface
{
    // METHODES SANS CORPS...
    public function faireA ();
    protected function faireB ();
    private function faireC ();

}

```


    EN PRATIQUE:
        ON A UN DEV1 QUI CODE LA CLASSE
        ET ON A UN DEV2 QUI VA APPELER LES METHODES DE CLASSE DE DEV1
        => ILS SE METTENT D'ACCORD SUR LES NOMS ET LES PARAMETRES DES METHODES

```php
<?php

// AU DEBUT, LES 2 DEVS SE METTENT D'ACCORD SUR UNE INTERFACE
interface MonInterface1
{
    // METHODES QUI DOIVENT ETRE CREEES
    function afficherPage ();
    function envoyerEmail ();
}

// CHAQUE DEV PEUT TRAVAILLER DANS SON COIN

// DEV1
class MaClasse1
    implements MonInterface1        // LE DEV1 S'ENGAGE ICI A RESPECTER MonInterface1
{
    // PHP VA VERIFIER SI LES METHODES SONT BIEN DEFINIES
    // => SINON PHP VA PREVENIR AVEC UNE ERREUR
    // Fatal error: Class MaClasse1 contains 2 abstract methods and must therefore be declared abstract 
    // or implement the remaining methods 

    function afficherPage ()
    {
        // ATTENTION: PHP SE CONTENTE DE VERIFIER QUE LE BLOC D'ACCOLADE EST PRESENT
        // MAIS IL PEUT ETRE VIDE ;-p
    }

    function envoyerEmail ()
    {

    }
}


// DEV2
class MaClasse2
{

    function faireTravail()
    {
        // JE PEUX UTILISER LE CODE DE DEV1
        $objet = MaClasse1;
        $objet->afficherPage(); // GRACE A L'INTERFACE, LE DEV2 SAIT QUELLE METHODE IL PEUT APPELER
    }
}

```


### TRAITS

    https://www.php.net/manual/fr/language.oop5.traits.php

    => COMPOSITION
    => PLUS FLEXIBLE

    AU LIEU DE FAIRE DE L'HERITAGE, ON PEUT PREFERER FAIRE DE LA COMPOSITION

    ON PEUT UTILISER LE CODE DU TRAIT COMME SI C'ETAIT LE CODE DE LA CLASSE

    AVANTAGE: ON PEUT COMPOSER UNE CLASSE AVEC PLUSIEURS TRAITS

    ATTENTION: ON NE PEUT PAS CREER D'OBJETS SUR UN TRAIT
        ALORS AVEC L'HERITAGE, ON PEUT CREER DES OBJETS AVEC LA CLASSE PARENTE

```php
<?php

trait MetierParent
{
    public $nom;
    function getNom()
    {
        return $this->nom;
    }
}

class Docteur
{
    // ATTENTION: ON EST L'INTERIEUR DU {}
    use MetierParent;
}


class Astronaute
{
    // ATTENTION: ON EST L'INTERIEUR DU {}
    use MetierParent;

}

$docteur = new Docteur;
$docteur->nom = "WHO";
echo $docteur->getNom();

$astronaute = new Astronaute;
$astronaute->nom = "BUCK ROGERS";
echo $astronaute->getNom();

```


## POINT ENTREE UNIQUE


    ON PEUT RAJOUTER UNE CONFIGURATION POUR APACHE
    DANS UN FICHIER .htaccess

    CE FICHIER VA ACTIVER LES RE-ECRITURES D'URLS
    => EN ANGLAIS REWRITE RULES

    https://httpd.apache.org/docs/2.4/fr/rewrite/intro.html


    HISTORIQUEMENT LES MODULE DE REWRITE_RULES
    EST UN MODULE OPTIONNEL DE APACHE
    EN PRATIQUE, EN 2020, IL EST ACTIF SUR LA PLUPART DES SERVEURS APACHE...
    (ATTENTION SUR MAC AVEC MAMP... DES FOIS IL N'EST PAS ACTIVE...)

    SI LA RACINE DU SITE EST SUR CETTE URL
    http://localhost/simplon/coder/cms-poo/
    ALORS IL FAUT DONNER SUR LA LIGNE
    RewriteBase /simplon/coder/cms-poo/

    SUR UN VRAI SITE, ON AURAIT
    https://monsite.fr/
    ALORS IL FAUT DONNER SUR LA LIGNE
    RewriteBase /


    => AVANTAGES
    * LE NAVIGATEUR CROIT DEMANDER DES FICHIERS
        MAIS LE SERVEUR REPOND CE QU'IL VEUT
        => SECURITE: ON CACHE LA PARTIE SERVEUR
    * SI ON VEUT FAIRE UN SITE AVEC DES MILLIERS DE PAGE
        => ON N'AURA PAS BESOIN D'AVOIR UN FICHIER PAR PAGE ;-p
        => TOUTES LES PAGES SERONT PRISES EN CHARGE PAR index.php ;-p
            

```
<IfModule mod_rewrite.c>
RewriteEngine On
RewriteBase /simplon/coder/cms-poo/

# CAS1: SIMPLE LE NAVIGATEUR DEMANDE index.php ON LUI DONNE
RewriteRule ^index\.php$ - [L]

# CAS2: PLUS COMPLIQUE, 
# SI LE NAVIGATEUR DEMANDE UNE URL
#                   QUI N'EST PAS UN FICHIER (!-f)
RewriteCond %{REQUEST_FILENAME} !-f

#                   QUI N'EST PAS UN DOSSIER (!-d)
RewriteCond %{REQUEST_FILENAME} !-d

# ALORS ON DELEGUE LE TRAVAIL A index.php
RewriteRule . /simplon/coder/cms-poo/index.php [L]

</IfModule>
```




