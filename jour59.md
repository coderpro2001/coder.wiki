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
    13H30 - 15H30 PROJET CLIENT
    15H30 - 15H45 PAUSE GOUTER
    15H45 - 17H30 INDIVIDUEL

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


## SURCHARGE DES METHODES DANS LES CLASSES ENFANTS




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

    EN PRATIQUE: SI VOUS AVEZ LE CHOIX, NE PAS UTILISER CETTE TECHNIQUE...
    MAIS DANS CERTAINS FRAMEWORKS (Symfony, ...) VOUS ALLEZ RENCONTRER CETTE TECHNIQUE...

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









