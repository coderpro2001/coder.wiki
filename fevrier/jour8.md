## JOUR 8

### LIEN LIVE SHARE

https://prod.liveshare.vsengsaas.visualstudio.com/join?6B19962B0C41AA48CEF09EF4EFC355EF1BF1

## RESUME DE L'EPISODE PRECEDENT


    POUR GERER UN PROJET WEB
    * ETAPE1: ALLER RENCONTRER LE CLIENT
        => PERMET DE CONSTRUIRE LE PERSONA CLIENT
        => OUTIL: ON PEUT UTILISER WORDPRESS + DIVI

    * ETAPE2: LISTE DES PAGES DE SON SITE
        => PAGE = CONTENU * TEMPLATE
        => CONTENU SERA FOURNI PAR LE CLIENT
        => TEMPLATE SERA LE TRAVAIL DU DEVELOPPEUR
        => OUTIL: ON PEUT AUSSI UTILISER WORDPRESS + DIVI


    DIFFERENTS TYPES DE SITE

    level1      onepage                         1 page
    level2      vitrine                         10 pages
    level3      blog                            100 pages
                    blog = vitrine + page actus/news/blog
    level4      cms                             1.000 pages
    level5      marketplace / site d'annonces   10.000 pages

    => ESSAYER DE CREER UN PORTFOLIO SUR CES TYPES DE SITES
    => POUR MONTRER VOS COMPETENCES DE DEVELOPPEUR

    SUIVANT LE NIVEAU DE DIFFICULTE, LES TECHNIQUES A METTRE EN OEUVRE SONT DIFFERENTES POUR OBTENIR LE SITE LE PLUS ADAPTE AUX BESOINS DU CLIENT


    LES TECHNOLOGIES UTILISEES 
    HTML
    CSS
    JS
    PHP
    SQL

    EN REALITE: ON NE CODE PAS DE ZERO
        ON S'APPUIE SUR DES OUTILS
        
        CMS  = FRAMEWORK + BACK-OFFICE       WORDPRESS
        FRAMEWORK                            LARAVEL

    OUTIL POUR FAIRE UN SITE
    WORDPRESS + DIVI
    => OUTIL POUR FAIRE UN SITE RAPIDEMENT SANS CODER

    POUR FAIRE DU E-COMMERCE, L'OUTIL LE PLUS UTILISE
    EST WORDPRESS + WOOCOMMERCE (EXTENSION)



## LEVEL1: OUTIL POUR CREER UN ONEPAGE

    APPRENDRE A CODER EN HTML ET CSS

    (PAS DE BASE DE DONNEES...)

## LEVEL2: OUTIL POUR CREER UN SITE VITRINE

    APPRENDRE A CODER EN HTML, CSS ET PHP

    (PAS DE BASE DE DONNEES...)

## LEVEL3: OUTIL POUR CREER UN SITE BLOG

    OUI, IL FAUT UNE BASE DE DONNEES
    ... ON VA UTILISER PHPMYADMIN

    HTML, CSS, PHP, JS, SQL

## DIVIDE AND CONQUER


    DIVISER POUR REGNER
    (SUN TZU... ART OF WAR)

    DANS LE MONDE TECHNIQUE:
    DIVISER LES PROBLEMES
    RASSEMBLER LES SOLUTIONS

    EGYTIEN (RICHE)
    SI IL VEUT UNE MONTAGNE DANS SON JARDIN
    IL NE DEPLACE PAS LA MONTAGNE D'UN BLOC
    IL DECOUPE LA MONTAGNE EN BRIQUES (10M)
    ET IL UTILISE PLEIN D'ESCLAVES POUR CONSTRUIRE DES PYRAMIDES

    DANS LE MONDE VIRTUEL, C'EST PLUS LEGER QUE DES BRIQUES


## PHP LANGAGE DE PROGRAMMATION

    VARIABLES
    VALEURS     NOMBRES, TEXTES, BOOLEENS

    $texte      = "bonjour";
    $nombre     = 123.45;
    $booleen    = true; // false

    OPERATEURS

    PHYSIQUEMENT, C'EST QUOI UNE VARIABLE

    FICHIER     => PARTIE DU DISQUE DUR
    VARIABLE    => PARTIE DE LA MEMOIRE VIVE


### OPERATEUR DE CONCATENATION

    LA CONCATENATION CONSISTE A RECOLLER DES TEXTES ENSEMBLE

    $nom = "bernard";
    $age = 50;

    // SI JE VEUX CONSTRUIRE LA PHRASE 
    // BONJOUR JE M'APPELLE bernard ET J'AI 50 ANS
    $phrase = "BONJOUR JE M'APPELLE " . $nom . " ET J'AI " . $age . ' ANS';

    // VERSION SIMPLIFIEE

    // ON A UNE VERSION SIMPLIFIEE POUR REDUIRE LE CODE
    // ON DOIT UTILISER DES GUILLEMETS DOUBLES ""
    $phrase2 = "BONJOUR JE M'APPELLE $nom ET J'AI $age ANS";

    echo $phrase2;

    AVEC PHP, ON SE RETROUVE SOUVENT A CREER DU CODE HTML
    (AVEC DES GUILLEMETS "")

    PHP VOUS UNE LIBERTE DE CREER VOS DELIMITEURS
    => SYNTAXE HEREDOC


    $titre3 = "MON TITRE3";
    $contenu = "LE CONTENU DE MON ARTICLE";

    $texte =
    <<<BALISEOUVRANTE

        <article>
            <h3>$titre3</h3>
            <p>$contenu</p>  
        </article>

    BALISEOUVRANTE;

    echo $texte;



    LA CONCATENATION NOUS SERT TOUT LE TEMPS EN PHP
    => TRES IMPORTANT

### VALEURS TABLEAUX

    // DANS UNE VARIABLE LA PLUPART DU TEMPS, ON VA MEMORISER UNE SEULE VALEUR
    $texte = "bonjour";

    // MAIS EST-CE QUE ON PEUT MEMORISER PLUSIEURS VALEURS DANS UNE SEULE VARIABLE ?
    // => DANS LES LANGAGES DE PROGRAMMATION
    // => TABLEAUX

    // ON CREE UN TABLEAU AVEC []
    // ET ON SEPARE LES VALEURS AVEC ,
    $tableau = [ "valeur1", "valeur2", "valeur3" ];

    // COMMENT JE FAIS POUR ACCEDER A UNE VALEUR EN PARTICULIER ?
    // SI JE VEUX RETROUVER LA 2E VALEUR
    $texte1 = $tableau[0];  // ON ACCEDE A UN ELEMENT PAR SON INDICE QUI COMMENCE A ZERO
    $texte2 = $tableau[1];
    $texte3 = $tableau[2];


    // DANS LE MONDE REEL => ON A LE MEME PRINCIPE AVEC LES ETAGES

## POUR SAVOIR LE NOMBRE D'ELEMENTS ON VA UTILISER count

    $tableau = [ "valeur1", "valeur2", "valeur3" ];
    $nombreElement = count($tableau);

## SI JE VEUX CHANGER UNE VALEUR DANS UN TABLEAU


    $tableau = [ "valeur1", "valeur2", "valeur3" ];
    // ... IL PEUT SE PASSER DES CHOSES...

    // POUR CHANGER LA VALEUR
    // ON UTILISE L'INDICE MAIS A GAUCHE DU =
    $tableau[1] = "nouvelle valeur";


    // SITUATION A UN MOMENT DONNE 10:58
    $panier = [ "produit1", "produit2" ];

    // LE VISITEUR CHANGE D'AVIS ET CHANGE DE PRODUIT
    $panier[1] = "produit3";

    // LE VISITEUR CHANGE D'AVIS ET CHANGE DE PRODUIT
    //$panier = [ "produit1", "produit3" ];

## SI ON VEUT AJOUTER UN ELEMENT EN PLUS DANS LE TABLEAU


    // EXEMPLE: LE CLIENT VA AJOUTER UN NOUVEL PRODUIT DANS LE PANIER
    $panier[] = "produit4";
    // ON NE DONNE PAS D'INDICE
    // => PHP COMPREND QU'IL FAUT AJOUTER UN NOUVEL ELEMENT A LA FIN

## FONCTIONS SUR LES TABLEAUX

    IL Y A DES DIZAINES DE FONCTIONS POUR MANIPULER LES TABLEAUX...

    https://www.php.net/manual/fr/ref.array.php


## STRUCTURES DE CONTROLE: BOUCLES 

DRY
Don't Repeat Yourself


echo "<h3>coucou</h3>";
echo "<h3>coucou</h3>";
echo "<h3>coucou</h3>";
echo "<h3>coucou</h3>";
echo "<h3>coucou</h3>";
echo "<h3>coucou</h3>";

## BOUCLE WHILE

LE PLUS PARAMETRABLE, MAIS LE PLUS COMPLIQUE

<?php

// POINT DE DEPART
$compteur = 1;
// POINT D'ARRIVEE
while ($compteur <= 60)
{
    echo "<h3>coucou</h3>";
    // CHAQUE PAS POUR AVANCER
    $compteur = $compteur + 1;
}

?>


## BOUCLE FOR

MOINS PARAMETRABLE QUE WHILE, MAIS PLUS SIMPLE

<?php

// ORDRE OBLIGATOIRE: POINT DE DEPART, POINT D'ARRIVEE, PAS POUR AVANCER
for ($compteur=0; $compteur < 60; $compteur = $compteur + 1)
{
    echo "<h3>coucou</h3>";
}

?>

## BOUCLE FOREACH

MOINS PARAMETRABLE QUE FOR MAIS C'EST LE PLUS SIMPLE
=> LA PLUPART DU TEMPS, ON SERA CONTENT AVEC foreach ;-p

LE FOREACH S'UTILISE AVEC UN TABLEAU
=> PERMET DE PARCOURIR LES ELEMENTS DU TABLEAU DE PREMIER AU DERNIER

<?php

$panier = [ "produit1", "produit2", "produit3" ];
foreach($panier as $produit)
{
    echo "<h4>$produit</h4>";
}


?>

LES BOUCLES PERMETTENT D'UTILISER LA PUISSANCE DU PROCESSEUR

EXEMPLE
UN ECRAN FULL HD => 1920x1080 pixels
=> 2 MILLIONS DE PIXELS
=> CHAQUE PIXEL EST COMPOSE DE 3 COULEURS (RGB)
=> CHAQUE SECONDE L'ORDINATEUR RAFRAICHIT 60 IMAGES PAR SECONDE (60FPS)
=> BOUCLES


## EXERCICE POUR CET APRES-MIDI

    CREER UNE SECTION AVEC UNE GALERIE D'IMAGES
    * ETAPE1 : COMMENCER EN HTML ET CSS
    * ETAPE2:   REMPLACER LE CODE HTML AVEC DU PHP
                POUR OBTENIR LA MEME CHOSE

    BONUS:
    * CREER PLUSIEURS SECTIONS EN UTILISANT DES BOUCLES DIFFERENTES
        * while
        * for
        * foreach


## EMMET RACCOURCI CODE

    POUR ECRIRE DU HTML PLUS RAPIDEMENT

    https://docs.emmet.io/cheat-sheet/

    https://docs.emmet.io/cheatsheet-a5.pdf

























