## JOUR 7

## LIEN LIVESHARE DU LUNDI 


    https://prod.liveshare.vsengsaas.visualstudio.com/join?918BAA35FDE14CA86095B3BBFA146DD19EEF

## PHP LANGAGE DE PROGRAMMATION

    * FRONT (NAVIGATEUR)
    HTML        LANGAGES DECLARATIFS
    CSS         LANGAGES DECLARATIFS
    (JS)        LANGAGE DE PROGRAMMATION

    * BACK (SERVEUR WEB)
    PHP         LANGAGE DE PROGRAMMATION
    (SQL)       LANGAGE DE REQUETE
                (Structured Query Langage)

    LANGAGE DECLARATIF: 
        JE CODE LE RESULTAT ATTENDU
        ET C'EST L'ORDINATEUR QUI SE DEBROUILLE POUR FAIRE LE TRAVAIL
        => PLUTOT FACILE
        exemple: text-align:center;

    LANGAGE PROGRAMMATION:
        JE CODE LES INSTRUCTIONS ETAPES PAR ETAPES
        ET L'ORDINATEUR SE CONTENTE DE SUIVRE MES INSTRUCTIONS
        => LA RESPONSABILITE REVIENT AU DEVELOPPEUR
        => PLUTOT DIFFICILE
        => LE DEVELOPPEUR DOIR SAVOIR OU IL VEUT ARRIVER COMME OBJECTIF


## EXERCICES PRATIQUES

    * JE CODE DE ZERO

    ONEPAGE
    VITRINE
    BLOG    (WEB LOG => JOURNAL INTIME MAIS PUBLIC)
    CMS     (Content Management System => WORDPRESS)
    SITE ANNONCES OU MARKETPLACE

    * J'UTILISE DES OUTILS EXISTANTS

    + WORDPRESS
    + LARAVEL   (FRAMEWORK)

    => OBJECTIF CONSTRUIRE VOTRE PORTFOLIO

    * JE CODE DE ZERO => LENT ET DIFFICILE
    * BIBLIOTHEQUE DE CODE (LIBRARY)
    * FRAMEWORK = BIBLIOTHEQUE + ORGANISATION SPECIFIQUE POUR L'UTILISER (DOSSIERS ET FICHIERS)
    * CMS = FRAMEWORK + BACK-OFFICE (PARTIE ADMINISTRATION)

## PHP BASES DE LANGAGES DE PROGRAMMATION

    (CE SERA AUSSI VALABLE POUR JS... COOL...)

    DOCUMENTATION DE REFERENCE POUR PHP
    (EN FRANCAIS MAIS AUSSI TRADUIT EN D'AUTRES LANGUES...)
    https://www.php.net/manual/fr/

    A LIRE UN JOUR OU L'AUTRE...
    https://www.php.net/manual/fr/langref.php


### VARIABLES ET VALEURS


    EN PHP, ON VA DONNER DES NOMS AUX VARIABLES POUR LES DISTINGUER
    EN PHP, LES NOMS DE VARIABLES COMMENCENT PAR $
    ET ENSUITE, ON PEUT UTILISER DE LETTRES ET DES CHIFFRES
    COMME CONVENTION, ON VA UTILISER LE camelCase

    $nomPage
    $ageUtilisateur

    A QUOI CA SERT UNE VARIABLE ?
    UNE VARIABLE SERT A MEMORISER UNE INFORMATION

    // EXEMPLE: JE VEUX MEMORISER 2 INFORMATIONS DANS 2 VARIABLES
    $nomVisiteur = "georges";
    $dateVisite  = "10/02/2020";

    // EXEMPLE2: PANIER D'ACHATS
    $produitCommande = "jeu";
    $prixProduit     = 10;
    $quantite        = 5;

    DANS LES VARIABLES, ON VA STOCKER DES INFORMATIONS
    => ON APPELLE CES INFORMATIONS DES VALEURS

    = OPERATEUR D'AFFECTATION

    $quantite        = 5;
    // DANS LA VARIABLE $quantite JE MEMORISE LA VALEUR 5

## VALEURS DIFFERENTES ET TYPAGE DES VALEURS

### VALEUR TEXTE

    ON VA UTILISER PHP POUR CREER DU CODE HTML
    => LE CODE HTML EST DU TEXTE
    => ON VA MANIPULER BEAUCOUP DE TEXTE AVEC PHP

    LES TEXTES SONT DES VALEURS QUI S'ECRIVENT ENTRE DES "" OU ''
    $nom   = "julie d'avignon";
    $ville = 'marseille';

    // EN HTML, JE VAIS AVOIR BESOIN DE ""
    // ET DONC EN PHP C'EST MIEUX DE DELIMITER LE TEXTE AVEC DES ''
    $balise = '<h1 class="titre1">titre de ma page</h1>';

    // IL Y ENCORE PLEIN D'AUTRES POSSIBILITES
    // MAIS JE LAISSE CA POUR PLUS TARD

### VALEURS NOMBRES

    // POUR UN NOMBRE, ON N'A PAS BESOIN DE DELIMITER AVEC DES "" OU ''
    $quantite       = 10;
    $prixUnitaire   =  3.99;    // LE POINT SERT DE VIRGULE

    $nombre = "10";     // ATTENTION: LA VALEUR EST UN TEXTE POUR PHP
    // LA PLUPART DU TEMPS, PHP VA CONVERTIR COMME IL FAUT
    // MAIS IL Y A DES SITUATIONS OU CA VA MAL SE PASSER...


### AFFCIHAGE DES VALEURS 

    AVEC PHP, POUR AFFICHER UNE VALEUR ON VA UTILISER echo

    <?php
    $nom = "paul";
    $age = 20;

    ?>

    SI ON VEUT AFFICHER CES INFORMATIONS DANS UNE PAGE
    => ON PEUT DEFINIR DES VARIABLES ET DES VALEURS DANS UN FICHIER
        ET LES UTILISER DANS UN AUTRE FICHIER

    <article>
        <h3>LE NOM EST <?php echo $nom ?></h3>
        <h4>SON AGE EST <?php echo $age ?></h4>
    </article>

### COMMENTAIRES EN PHP

    <?php

    // LIGNE DE COMMENTAIRE
    /*
        BLOC DE COMMENTAIRE
        SUR PLUSIEURS LIGNES
    */

    ?>

### COMMENTAIRES EN HTML

    <!-- LIGNE DE COMMENTAIRE -->
    <!--
        BLOC DE COMMENTAIRE SUR PLUSIEURS LIGNES
    -->

## COMMENTRAIRES EN CSS

    /* LIGNE DE COMMENTAIRE CSS */
    /*
        BLOC DE COMMENTAIRE CSS
    */


## OPERATIONS SUR LES NOMBRES

    A LA BASE, UN ORDINATEUR EST UNE CALCULATRICE

    ON A BESOIN DE FAIRE DES OPERATIONS

    * ADDITION              +
    * SOUSTRACTION          -
    * MULTIPLICATION        *
    * DIVISION              /
    * RESTE DE LA DIVISION  %
        (MODULO)


    $somme          = 10 + 20;       // 30
    $quantite       = 5;
    $prixUnitaire   = 4;

    // ON FAIT LA MULTIPLICATION ENTRE LA VALEUR DES VARIABLES
    $prixTotal      = $quantite * $prixUnitaire;    // 20

    $tauxTVA    = 20;
    $prixHT     = 100;
    // FORMULE DE CALCUL
    $prixTTC    = $prixHT * ( 1 + $tauxTVA / 100);
    // 120      = 100 * (1 + 20 / 100);

    // FORMULE EQUIVALENTE
    $prixTTC    = $prixHT + $prixHT * $tauxTVA / 100;
    // 120      = 100 + 100 * 20 / 100;



    // EXEMPLE DE MODULO (RESTE DE LA DIVISION)
    $montant = 101;
    $billet   = 5;

    // 101 = 5 * 20 + 1;
    $nombreBillet   = $montant / $billet;
    // SI ON VEUT CONNAITRE LE RESTE DE LA DIVISION
    $reste          = $montant % 5;    // 1


### VALEURS BOOLEENNES


    UNE VALEUR BOOLEENNE EST true OU false
    ON A BESOIN DES BOOLEENS CAR CE SONT LES RESULTATS DES OPERATEURS DE COMPARAISON


    * COMPARAISON
    * EGALITE                   ==
    * DIFFERENCE                !=
    * INFERIEUR OU EGAL         <=
    * INFERIEUR STRICT          <
    * SUPERIEUR OU EGAL         >=
    * SUPERIEUR STRICT          >

### COMPARER DES TEXTES


    $nom1 = "georges";
    $nom2 = "julie";

    // ATTENTION A NE PAS SE MELANGER LES PINCEAUX ENTRE = ET ==
    $resultatBooleen = ($nom1 == $nom2);    // false

    $nombre1 = 123;
    $nombre2 = 456;
    $resultatBooleen = ($nombre1 <= $nombre2);  // true


### NEGATION D'UN BOOLEEN !

    $test1 = true;
    $test2 = ! $test1;      // false


### OPERATEUR LOGIQUES AND et OR


    $test1 = true;
    $test2 = false;

    // SI UN DES 2 EST true ALORS LE RESULTAT EST true
    $ou   = $test1 OR $test2;   // true

    // IL FAUT QUE LES 2 SOIENT true POUR QUE LE RESULTAT SOIT true
    $et   = $test1 AND $test2; // false


    TABLE DE VERITE     AND

                    $A
                    false       true
    -------------------------------------                
    $B   false   |    false       false
        true    |    false       true



    TABLE DE VERITE     OR

                    A
                    false       true
    B   false       false       true
        true        true        true

    // EXEMPLE AVEC BOOLEENS
    $a = true;
    $b = false;
    $test = ($a == $b);


## STRUCTURES DE CONTROLE: CONDITIONS

    <?php


    // NORMALEMENT PHP LIT LES INSTRUCTIONS LIGNE PAR LIGNE
    // ligne1
    // ligne2
    // ligne3

    // ON PEUT FAIRE PLUS COMPLIQUE

    // ligne1
    // ligne2

    // ON NE NA EXECUTER QUE UNE DES 2 LIGNES
    // SOIT ligne3 SOIT ligne4
    // MAIS JAMAIS LES 2
    if ($test == true)
    {
        // ligne3
    }
    else
    {
        // ligne4
    }

    // else EST OPTIONNEL
    // SI ON N'A PAS DE CODE A EXECUTER DANS else
    // ON PEUT NE PAS LE METTRE


    if ($test == true)
    {
        // instructions si $test est vrai
    }
    // sinon, on ne fait rien

    if ($test1 == true)
    {

    }
    elseif ($test2 == true)
    {

    }
    elseif ($test3 == true)
    {

    }
    else
    {

    }



    // IMPORTANT
    // L'INTELLIGENCE DES PROGRAMMES REPOSE SUR if else


    ?>


### CONVENTIONS DE NOMMAGE

    camelCase   => ON SEPARE LES MOTS AVEC UNE MAJUSCULE    *
                    (bosse du chameau)
    DromelCase  => UNE MAJUSCULE AU DEBUT                   
                    (bosses du dromadaire)

    snake_case  => ON SEPARE LES MOTS AVEC UN SOULIGNE _    
                    (serpent qui rampe)

    kebab-case  => ON SEPARE LES MOTS AVEC UN TRAIT D'UNION - 
                    (brochette-de-viande)
                    exemple CSS: font-size

    => EN PHP - VEUT DIRE SOUSTRACTION
    kebab-case  => PHP COMPREND FAIRE UNE SOUSTRACTION


    // ATTENTION: PHP FAIT LA DIFFERENCE ENTRE MAJUSCULES ET MINUSCULES
    // ON A 2 VARIABLES DIFFERENTES
    $villeresidence = "marseille";
    $villeResidence = "marseille";



## EXERCICES PRATIQUES POUR CET APRES-MIDI


    * CETTE SEMAINE: TRAVAILLER SUR LES 2 SITES EN PHP
        ONEPAGE         
        VITRINE

        DECOUPER SON CODE EN PLUSIEURS FICHIERS .php
        ET CREER DES VARIABLES AVEC DES VALEURS
        ET LES AFFICHER DANS LE HTML

    * CREER UN SOUS-DOSSIER 
        projet/onepage/
        projet/vitrine/
        
        ET SI BESOIN POUR LE CODE D'AUJOURD'HUI...
        projet/jour7/


### ARBORESCENCE POUR SITE ONEPAGE

    onepage
    ├── index.php
    ├── assets
    │   └── img
            ├── photo1.jpg
    │       └── photo2.jpg 
    │   └── css
    │       └── style.css 
    └── php
        └── view
            ├── footer.php
            ├── header.php
            └── section-cv.php

### ARBORESCENCE POUR SITE VITRINE

    vitrine
    ├── index.php
    ├── produits.php       
    ├── contact.php       
    ├── php
    │   └── view
    │       ├── footer.php
    │       ├── header.php
    │       ├── section-index.php
    │       ├── section-produits.php
    │       └── section-contact.php
    ├── assets
    │   └── css
    │       └── style.css 



### POUR AVOIR DES URLS PLUS COURTES

    ON PEUT DEMARRER UN SERVEUR WEB AVEC PHP (SANS APACHE)

    OUVRIR UN TERMINAL DANS LE DOSSIER DU PROJET 
    PAR EXEMPLE onepage/
    ET LANCER LA LIGNE DE COMMANDE

    sudo php -S localhost:84

    CELA VA DEMARRER UN SERVEUR WEB 
    QUI VA ASSOCIER LE DOSSIER onepage/
    AVEC L'URL http://localhost:84/

    CHANGER DE PORT SI ON VEUT LANCER PLUSIEURS SERVEURS WEBS
    EN MEME TEMPS


## CSS 

hover RACCOURCI POUR HANDLE OVER
HANDLE 
=> CURSEUR DE LA SOURIS

HANDLE OVER 
=> QUAND LE CURSEUR DE LA SOURIS EST AU DESSUS DE LA BALISE

## CSS height

ON PEUT UTILISER PLUSIEURS UNITES DIFFERENTES

px      PIXELS
%       RELATIF AU PARENT
rem     Root EM => PAR RAPPORT A LA TAILLE DE POLICE RACINE
vh      HAUTEUR DE L'ECRAN
vw      LARGEUR DE L'ECRAN
vmin    LE PLUS PETIT ENTRE vh ET vw
vmax    LE PLUS GRAND ENTRE vh ET vw
...

    EXEMPLE:

    section {
        min-height:100vh; /* vh HAUTEUR DE L'ECRAN 100vh => 100% */
        padding-top: 80px;
    }

## CSS position fixed

    PERMET DE GARDER UN ELEMENT TOUT LE TEMPS VISIBLE A L'ECRAN
    header {
        /* NE PAS OUBLIER LES COORDONNEES top ET left */
        position:fixed; 
        top:0;
        left:0;
    } 


## CSS PSEUDO SELECTEUR :hover


    ON PEUT RAJOUTER UN CODE CSS QUI NE S'ACTIVE QUE SI LA SOURIS PASSE SUR LA BALISE


## CSS transition

    SI ON VEUT UNE ANIMATION ENTRE LES 2 BLOCS DE REGLES CSS


## CSS transform

    ON PEUT CREER DES TRANSFORMATIONS (rotation, zoom, etc...)

## CSS border, padding et margin


    padding     => espace entre le texte et la bordure
    margin      => espace entre la bordure et les autres balises


    margin
    border ----------------
    padding
        texte interieur de la balise


    border-radius   POUR ARRONDIR LES ANGLES DES BORDURES


## CSS BACKGROUND 

    ON PEUT AJOUTER UNE COULEUR DE FOND
    background-color

    ET ON PEUT AJOUTER UNE IMAGE DE FOND
    background-image

    #s1 {
        background-image: url('assets/img/bureau.jpg');
    }





















