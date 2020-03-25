## JOUR 31

## LIENS 

    LIVESHARE


https://prod.liveshare.vsengsaas.visualstudio.com/join?37DA191BC941F698BF1EA6C9E763BE4B15D4

    ZOOM

https://zoom.us/j/619258395?pwd=Q0Q2UnNHK1hkaFpPVUU0bFBNTUtGZz09


## RESUME DE L'EPISODE PRECEDENT


    * WORDPRESS
        CREATION DE THEME 
            CREER PLUSIEURS TEMPLATES DANS LE MEME THEME

    * PROGRAMMATION ORIENTE OBJET
        ETAPE IMPORTANTE 
        TECHNIQUE DE PROGRAMMATION => NIVEAU DEMANDE PAR LES ENTREPRISES
        => VOUS POUVEZ AJOUTER SUR VOS CVs...

    * PROJETS EN EQUIPE
        VOUS AVEZ DEFINI VOS PROJETS
        POINT D'AVANCEMENT CHAQUE JOUR
        => TOUT LE MONDE PARTAGE SON EXPERIENCE ;-p

## PROGRAMME DE LA JOURNEE

    09H30 - 11H00   WORDPRESS
    11H15 - 12H30   COURS PHP / JS => ORIENTE OBJET
    13H30 - 15H00   PROJET EQUIPE
    15H00 - 15H30   CHECKPOINT AVANCEMENT PROJET
    15H45 - 17H30   INDIVIDUEL

## CHOIX DES TECHNOLOGIES

    * COUTS DES TECHNOLOGIES

    EXEMPLE: MICROSOFT => LICENCES A PAYER (UNITAIRES MAIS AUSSI ABONNEMENTS DU CLOUD...)

    HTML, CSS, JS, PHP, SQL
    => LANGAGES OPEN-SOURCE ET EN PLUS GRATUIT
    => BEAUCOUP D'HEBERGEURS PROPOSENT LES LOGICIELS OPEN-SOURCE ET GRATUITS
    => ILS N'ONT PAS A PAYER DE LICENCE

    * COMPETENCES A TROUVER POUR EMBAUCHER LES SALARIES/PRESTATAIRES

    EST-CE QUE ON PEUT TROUVER FACILEMENT ET POUR PAS CHER (=> SALAIRE MOINS ELEVE...)
    => POPULARITE ET FACILITE D'APPRENTISSAGE 
        (OFFRE DE COMPETENCES)
    => FACILE A APPRENDRE 
        => LES DEBUTANTS PEUVENT UTILISER LES OUTILS    
        => SALAIRE MOINS ELEVE QUE UN EXPERT (+25%-50% QUE UN DEBUTANT)

    CHERCHER SUR GOOGLE LES DERNIERES INFOS

    * SALARIE
    http://www.e-works.fr/blog/etude-salaires-remunerations-developpeurs-php-france-2020/

    * FREELANCE
    https://www.malt.fr/t/barometre-tarifs/tech/developpeur-backend

    ORDRE DE GRANDEUR EN FRANCE
    UN SALARIE => 1.000 EUROS DE CHIFFRE D'AFFAIRE PAR SEMAINE
    SUR 4 SEMAINES 
        => 4.000 EUROS FACTURES (LE CLIENT PAYE)
        => QUAND ON ENLEVE LES TAXES, LES CHARGES, etc...
        => IL RESTE 2.000 EUROS POUR PAYER LE SALARIE

    * DU POINT DE VUE DES DEVELOPPEURS

    PLUS VOUS DEVENEZ SPECIALISTE DANS UNE TECHNOLOGIE
    => PLUS VOTRE SALAIRE PEUT AUGMENTER

    => INTERET DES TECHNOS OPEN-SOURCE
    => ON PEUT ACCUMULER DE L'EXPERIENCE ET LA RE-UTILISER DANS UNE AUTRE ENTREPRISE

    INTERESSANT POUR LES DEVELOPPEURS
    MAIS AUSSI POUR LES ENTREPRISES


## CHOIX DES TECHNOLOGIES POUR LA FORMATION

    TECHNOLOGIES FACILE A APPRENDRE POUR DES DEBUTANTS
    AUSSI TECHNOLOGIES MAJORITAIRES EN PART DE MARCHE

    HTML, CSS, JS   => STANDARD HTML5 POUR LE WEB
    PHP, SQL        => TECHNOLOGIES MAJORITAIRES COTE SERVEUR WEB

    * STATISTIQUES SUR LES USAGES DES TECHNOS
    https://w3techs.com/

    PHP         => 80% DES SITES INTERNET
    WORDPRESS   => 36% DES SITES INTERNET

    * EVOLUTION SUR 10 ANS DES PARTS DE MARCHE

    https://w3techs.com/technologies/history_overview/programming_language/ms/y

    https://w3techs.com/technologies/history_overview/content_management/all/y


## TEMPLATES AVEC UN THEME WORDPRESS

    DANS LE DOSSIER montheme/page-templates
    ON CREE UN FICHIER PAR TEMPLATE
        template-.php
        template-services.php
        ...

    POUR QUE WORDPRESS DISTINGUE LES DIFFERENTS TEMPLATES, ON DOIT AJOUTER UNE ANNOTATION

```php
<?php
/**
 * 
 * Template Name: MON TEMPLATE SERVICES
 * 
 * (attention: pas d'espace avant:)
 * 
 * ANNOTATION: 
 *  COMMENTAIRE POUR LE LANGAGE
 *  MAIS C'EST DU CODE POUR LE FRAMEWORK
 */


```

### DECOUPAGE EN MORCEAUX

    DANS UN THEME, ON PEUT AVOIR PLUSIEURS TEMPLATES
    MAIS CHAQUE TEMPLATE VA AUSSI AVOIR DES ELEMENTS COMMUNS
        HEADER
        FOOTER
        ...

    DRY => DON'T REPEAT YOURSELF
        => ON ESSAIE DE CENTRALISER LES CODES COMMUNS
            ET DE LES REUTILISER

    => ON VA DECOUPER CHAQUE TEMPLATE EN MORCEAUX
    => UN TEMPLATE VA SE COMPOSER DE DIFFERENTS FICHIERS PHP


    // AVEC LE FRAMEWORK WORDPRESS
    // ON A DES FONCTIONS POUR OBTENIR LE MEME RESULTAT
    get_header();
    get_template_part("template-parts/section-index"); // ATTENTION ON NE MET PAS .php
    get_footer();

    DOCUMENTATION SUR LES FONCTIONS DE WORDPRESS

    https://developer.wordpress.org/reference/functions/get_header/

    https://developer.wordpress.org/reference/functions/get_template_part/

    https://developer.wordpress.org/reference/functions/get_footer/


    NOTE:
    WORDPRESS A ETE CREE EN 2003
    AVEC DU CODE PHP EN PROGRAMMATION FONCTIONNELLE
    MAIS AVEC LE TEMPS, MAINTENANT LE CODE DE WORDPRESS A BEAUCOUP EVOLUE
    ET IL Y A DE PLUS EN PLUS DE CODE EN PROGRAMMATION ORIENTE OBJET
    => COTE PENIBLE ACTUELLEMENT
    => ON A UN MELANGE/MIX ENTRE FONCTIONNEL ET OBJET QUI COHABITE

    AUTOMATTIC, L'ENTREPRISE QUI ENCADRE LE DEVELOPPEMENT DE WORDPRESS
    A LEVE 300 MILLIONS DE DOLLARS FIN 2019
    https://techcrunch.com/2019/09/19/automattic-raises-300-million-at-3-billion-valuation-from-salesforce-ventures/



## COURS PHP ORIENTE OBJET

    EN PROGRAMMATION ORIENTE OBJET, ON CREE DES CLASSES
    ET ON RANGE NOS FONCTIONS DEDANS
        => VOCABULAIRE: 
            UNE FONCTION RANGEE DANS UNE CLASSE EST APPELEE UNE METHODE

    CREER UN OBJET A PARTIR DE LA CLASSE
    => VOCABULAIRE: INSTANCIATION

    ET ENSUITE ON PASSE PAR L'OBJET POUR APPELER LA METHODE

```php
<?php

// ETAPE1: DECLARATION DE LA CLASSE ET DES METHODES
class MaClasse
{
    // METHODES
    function afficherTest ()
    {
        // C'EST ICI QUE LE DEVELOPPEUR ECRIT SON CODE
        echo "<h1>TEST</h1>";
    }
}

// ETAPE2: INSTANCIATION DE L'OBJET A PARTIR DE LA CLASSE
// POURQUOI ?
$objet = new MaClasse;


// ETAPE3: APPELER LA METHODE AVEC L'OBJET
$objet->afficherTest();

```

### PROGRAMMATION PAR CLASSE: PLUS SIMPLE

```php
<?php

// ETAPE1
class MaClasse2
{
    // METHODES STATIC
    static function afficherTestStatic ()
    {
        echo "<h1>TEST STATIC</h1>";
    }
}

// ETAPE2
MaClasse2::afficherTestStatic();

```

## COMPARAISON AVEC LE MONDE REEL ET LA PROGRAMMATION ORIENTE OBJET

    POURQUOI ON DOIT CREER UN OBJET ?

    COMPARAISON SIMPLE
    DANS LE MONDE PROFESSIONNEL
    ON A DES METIERS                        => UNE CLASSE
        ET CHAQUE METIER A DES COMPETENCES  => DES METHODES
        ET UN SAVOIR FAIRE SPECIFIQUE AU METIER

    Developpeur
        ecrireCode
        faireSite
        analyserCode
        ...

```php
<?php

    // METIER
    class Developpeur
    {
        // METHODES
        function ecrireCode ()
        {

        }

        function faireSite ()
        {
            echo "(OUI CA AVANCE...)";
        }

        function analyserCode ()
        {

        }
    }

    // SI UN CLIENT A BESOIN DE CREER UN SITE
    // IL DOIT PASSER PAR UN DEVELOPPEUR
    $guillaume = new Developpeur;

    // ET C'EST GUILLAUME QUI REALISE LE TRAVAIL
    $guillaume->faireSite();

```


    Formateur
    Menuisier
        raboter
        scier
        poncer
        ...

    class Menuisier
    {
        // METHODES
        function raboter()
        {

        }
        function scier ()
        {

        }
        function poncer ()
        {

        }
    }   


    Tisserand
    Pizzaiolo
        fairePate
        faireTournerPate
        cuirePizza
        ...
    Avocat


## APPROCHE PHILOSOPHIQUE DE LA PROGRAMMATION ORIENTE OBJET ;-p

    AVEC LA POO, ON IMAGINE QUE NOTRE PROGRAMME EST ORGANISEE COMME UNE ENTREPRISE

    DANS NOTRE CODE, ON VA AVOIR DES CLASSES    (METIERS)
    ET ON AURA DES OBJETS                       (EMPLOYES)
    QUI APPELLERONT LES METHODES                (FAIRE LE TRAVAIL)

    CHAQUE CLASSE EST RESPONSABLE D'UNE PARTIE DE L'APPLICATION

    * EN TERME D'ECRITURE DE CODE
    LA POO AJOUTE AUSSI UNE MEILLEURE LISIBLITE

    * PROGRAMMATION FONCTIONNELLE
    => ON NOMME LES FONCTIONS AVEC DES VERBES

    function afficherSection ($nomSection)
    {
        // ...
    }

    afficherSection("galerie");
    // EN FRANCAIS => IMPERATIF (DONNER UN ORDRE)
    // VERBE COMPLEMENT
    // VERBE        => NOM DE LA FONCTION
    // COMPLEMENT   => PARAMETRE
    // (SOUVENT ON PARLE DE PROGRAMMATION IMPERATIVE POUR LE FONCTIONNEL)

    * AVEC LA POO

    class Menuisier
    {
        // METHODE
        function scier ($produit)
        {
            echo "(JE SCIE $produit...)";
        }
    }

    $momo = new Menuisier;
    $momo->scier("planche en bois");    // PHP VA FAIRE $produit = "planche en bois"

    // EN FRANCAIS: ON FAIT DES PHRASES 
    //      SUJET VERBE COMPLEMENT
    // EN CODE POO:
    //      OBJET METHODE PARAMETRE

    // => LE CODE DEVIENT PLUS LISIBLE
    // CAR PLUS PROCHE DU LANGAGE NATUREL

## SI ON REPREND LES ETAPES POUR REALISER UN PROJET

    AU DEBUT, LE DEVELOPPEUR RENCONTRE LE CLIENT POUR RECUEILLIR LES BESOINS DU CLIENT
    => ANALYSE DES BESOINS
    => VA ABOUTIR AU CAHIER DES CHARGES (CONTRAT...)


    EXEMPLE:
    JE VEUX CREER UN SITE 
    POUR PRESENTER UN JEU QUI EST EN COURS DE REALISATION
    LE SITE DOIT AFFICHER 
        UNE PAGE D'ACCUEIL
        UNE PAGE CONTACT
        UNE PAGE PRESENTATION

    LE DEVELOPPEUR ET LE CLIENT DISCUTENT EN LANGAGE NATUREL 
    (SUJET VERBE COMPLEMENT)    
    => LE CAHIER DES CHARGES EST ECRIT EN FRANCAIS (LANGAGE NATUREL)

    LE TRAVAIL DU DEVELOPPEUR EST UN TRAVAIL DE TRADUCTION 
    DU FRANCAIS EN LANGAGE DE PROGRAMMATION

    SI LE DEVELOPPEUR UTILISE UN LANGAGE ORIENTE OBJET
    => PLUS FACILE POUR CODER

    DANS LE CAHIER DES CHARGES, IL Y AURA DES PHRASES
    LE SITE DOIT AFFICHER 
        UNE PAGE D'ACCUEIL
        UNE PAGE CONTACT
        UNE PAGE PRESENTATION

    // TRADUCTION DU FRANCAIS 
    //      SUJET VERBE COMPLEMENT
    // EN POO
    //      OBJET METHODE PARAMETRE
    $site->afficherPage("accueil");
    $site->afficherPage("contact");
    $site->afficherPage("presentation");


    * AMBITIONS AVEC LA POO...
    AVOIR DES OUTILS DE GENERATION AUTOMATIQUE DE CODE A PARTIR DU LANGAGE NATUREL
    => LANGAGE UML (Unified Modelling Language)...

    * ACTUELLEMENT, IL Y A BEAUCOUP DE TRAVAUX EN INTELLIGENCE ARTIFICIELLE
    => EST-CE QU'IL Y AURA DES OUTILS QUI VONT CODER A PARTIR DU LANGAGE NATUREL ?


















