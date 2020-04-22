## JOUR 34

## LIENS

    NOUVEAU LIEN LIVESHARE 

https://prod.liveshare.vsengsaas.visualstudio.com/join?8BB41BF21E0EECACDCBF5493D086EB909A28


    ZOOM

https://zoom.us/j/344773449?pwd=N2p5dDhOWC9GOXVIWGRKeWJ4RXpBdz09



## DES QUESTIONS ?


## CETTE SEMAINE 

LUNDI ET MARDI AVEC LONG HAI 

MERCREDI, JEUDI, VENDREDI AVEC LIONEL

## SUJETS A AVANCER

    WORDPRESS
    PHP ORIENTE OBJET
    JS AVEC AJAX
    CSS MEDIA QUERIES

    PROJETS EN EQUIPE EN COURS
    EVALUATIONS INDIVIDUELLES


    09H40 - 11H00   WORDPRESS
    11H15 - 13H00   PHP ORIENTE OBJET / AJAX
    14H00 - 15H30   PROJET EQUIPE
    15H00 -         REUNION AVEC BLANDINE (LONG-HAI ET LIONEL)
    15H30 - 15H45   PAUSE
    15H45 - 16H15   POINT D'AVANCEMENT PROJET
    16H15 - 17H30   INDIVIDUEL

## THEME WORDPRESS (WORDPRESS COMME FRAMEWORK)

    ON PEUT INSTALLER UNE EXTENSION POUR MIEUX COMPRENDRE LES TEMPLATES DU THEME

    * WHAT THE FILE
    VA DONNER LES FICHIERS DU THEME QUI SONT UTILISES 
    COMME TEMPLATE POUR AFFICHER UNE PAGE

    https://wordpress.org/plugins/what-the-file/


    NOTE: UNE EXTENSION DANS WORDPRESS 
        EST UN MODULE DE CODE SUPPLUMENTAIRE 
        QU'ON PEUT AJOUTER A NOTRE SITE
        POUR ENRICHIR VOTRE SITE AVEC PLUS DE FONCTIONNALITES

        https://wordpress.org/plugins/


    SI VOUS AVEZ DES BLOCAGES POUR INSTALLER UNE EXTENSION,
    IL FAUT AJOUTER UN PARAMETRAGE DANS LE FICHIER wp-config.php
    (DANS LE DOSSIER RACINE DE WordPress)


```php

// https://wordpress.org/support/article/editing-wp-config-php/
define( 'FS_METHOD', 'direct' );

```


### FAILLES DE SECURITE SUR LES EXTENSIONS WORDPRESS

    ATTENTION: 
    LA PLUPART DES FAILLES DE SECURITE D'UN SITE AVEC WORDPRESS
    PROVIENNENT DU CODE DU THEME ACTIVE
    OU BIEN DES EXTENSIONS AJOUTEES

    BIEN CHOISIR DES THEMES/EXTENSIONS 
    * BEAUCOUP D'UTILISATEURS
    * BIEN NOTES
    * MIS A JOUR RECEMMENT

https://www.wpserveur.net/securite-wps/


### COMMENT AJOUTER UNE IMAGE A LA UNE 

    EN PLUS DU TITRE ET DU CONTENU
    ON VEUT POUVOIR ASSOCIER UNE IMAGE AVEC CHAQUE PAGE


    DANS LE FICHIER functions.php

        // DECLARE A WORDPRESS QUE NOTRE THEME VEUT UTILISER LES IMAGES A LA UNE
        // https://developer.wordpress.org/reference/functions/add_theme_support/
        add_theme_support( 'post-thumbnails' );


    ET ENSUITE DANS LE THEME, 
    ON PEUT FAIRE APPEL A LA FONCTION the_post_thumbnail() DANS LA BOUCLE


    https://developer.wordpress.org/reference/functions/the_post_thumbnail/

```php
    <section>
        <?php

if (have_posts()) :         // FAIT LA REQUETE SELECT SUR LA BASE DE DONNEES SQL
   while (have_posts()) :
      the_post();           // FAIT LE CODE PHP fetchAll


      echo "<h2>";
      the_title();
      echo "</h2>";

      
      echo "<p>";
      the_content();
      echo "</p>";

      the_post_thumbnail();

   endwhile;
endif;

        ?>
        </section>

```


## BOUCLES MULTIPLES


ON PEUT RAJOUTER DU CODE POUR ALLER CHERCHER LES ARTICLES FILTRES SUIVANT DES CRITERES PRECIS
EXEMPLE:    ON VA AJOUTER L'AFFICHAGE DES ARTICLES 
            DE LA CATEGORIE sport 
            DANS LA PAGE DES SERVICES


https://developer.wordpress.org/themes/basics/the-loop/#multiple-loops

```php
<?php

// BOUCLE MULTIPLE
// https://developer.wordpress.org/themes/basics/the-loop/#multiple-loops

// Example argument that defines three posts per page. 
$args = [ 
   "posts_per_page"     => 3,
   "category_name"      => "sport",
]; 
 
// POO: ON INSTANCIE UN OBJET DEPUIS LA CLASSE WP_Query
// Variable to call WP_Query. 
$the_query = new WP_Query( $args ); 

// ON APPELLE DES METHODES AVEC L'OBJET have_posts
if ( $the_query->have_posts() ) : 
    // Start the Loop 
    while ( $the_query->have_posts() ) : $the_query->the_post(); 
?>    
        <article>
            <?php the_post_thumbnail() ?>
            <h3><?php the_title() ?></h3>
            <div><?php the_content() ?></div>
        </article>
<?php        
    // End the Loop 
    endwhile; 
else: 
    // If no posts match this query, output this text. 
    _e( 'Sorry, no posts matched your criteria.', 'textdomain' ); 
endif; 
 
wp_reset_postdata(); 
?>
```

## BALISE img ET ATTRIBUT srcset

    WORDPRESS VA CREER PLUSIEURS IMAGES DE DIFFERENTES TAILLES POUR CHAQUE IMAGE UPLOADE

    POUR OPTIMISER L'AFFICHAGE DES IMAGES SUIVANT LA TAILLE DES ECRANS
    ON PEUT UTILISER L'ATTRIBUT srcset
    ...

https://www.alsacreations.com/article/lire/1621-responsive-images-srcset.html


## PROGRAMMATION PAR CLASSE

```php
<?php


// ETAPE1: DECLARATION DE LA CLASSE ET DES METHODES
class Enseignant
{
    // PROPRIETES DE CLASSE => static
    // VOCABULAIRE: UNE PROPRIETE EST UNE VARIABLE RANGEE DANS UNE CLASSE
    static $cours = "PHP";
    // ...

    // PROGRAMMATION PAR CLASSE => METHODE static
    static function faireGreve ()
    {
        echo "(ON FAIT GREVE)";
        // SI JE VEUX UTILISER LA PROPRIETE static
        echo Enseignant::$cours;
    }

    static function corrigerExamen ()
    {

    }

    static function expliquer ()
    {

    }
}

// ETAPE2: APPEL A LA METHODE STATIC EN PASSANT PAR LA CLASSE
Enseignant::faireGreve();


// ATTENTION DIFFERENCE ENTRE Boucher ET Bucheron ;-p
// LE Bucheron COUPE LES ARBRES
// LE Boucher COUPE LA VIANDE
class Bucheron
{
    // PROPRIETES static
    static $outil = "Hache";

    // METHODES static
    static function couper ()
    {
        // LECTURE DE LA VALEUR DANS LA PROPRIETE
        echo "(couper avec " . Bucheron::$outil . ")";
    }

}


// SI JE VEUX APPELER LA METHODE couper
Bucheron::couper();

// ECRIRE UNE VALEUR DANS LA PROPRIETE
// SI JE VEUX DONNER UNE VALEUR A LA PROPRIETE static
Bucheron::$outil = "Scie";

// SI JE VEUX APPELER LA METHODE couper
Bucheron::couper();


```


## CHARGEMENT AUTOMATIQUE DE CLASSE

POUR LE MOMENT, ENTRE FONCTIONNEL ET ORIENTE OBJET
=> ON A UN CONTAINER SUPPLEMENTAIRE QUI EST LA CLASSE
=> PLUS PENIBLE DE CODER EN ORIENTE OBJET

=> ON VA GAGNER SUR UN AUTRE POINT
=> CHARGEMENT AUTOMATIQUE DE CLASSE
=> PHP PEUT ALLER CHERCHER LE CODE D'UNE CLASSE AU MOMENT OU PHP EN A BESOIN
    => SIMPLIFICATION LE CODAGE
            ON N'A PLUS A GERER LES require_once POUR CHAQUE CLASSE

    => AMELIORER LES PERFORMANCES
            PHP NE CHARGE QUE LE CODE DES CLASSES DONT IL A BESOIN
            PHP CHARGE LE CODE JUSTE AU MOMENT OU IL EN A BESOIN


```php
// ON VA POUVOIR METTRE EN PLACE UN CHARGEMENT AUTOMATIQUE DE CLASSE
// https://www.php.net/manual/fr/function.spl-autoload-register.php
// UN PEU COMME LES addEventListener EN JS...
spl_autoload_register(function($nomClasse){
    // DEBUG 
    echo "<h4>(PHP A BESOIN DE CHARGER $nomClasse)</h4>";
    // ???
    // SI ON VEUT FAIRE PLAISIR A PHP, IL FAUT CHARGER LE CODE DE LA CLASSE ATTENDUE
    // ON A ETE MALIN
    // LE FICHIER A LE MEME NOM QUE LA CLASSE
    require_once "php/class/$nomClasse.php";

});


```


AUTRE VERSION PLUS LISIBLE

```php
<?php
// ON VA POUVOIR METTRE EN PLACE UN CHARGEMENT AUTOMATIQUE DE CLASSE
// https://www.php.net/manual/fr/function.spl-autoload-register.php
// UN PEU COMME LES addEventListener EN JS...
function chargerCodeClasse ($parametre)
{
    // DEBUG 
    echo "<h4>(PHP A BESOIN DE CHARGER $parametre)</h4>";
    // ???
    // SI ON VEUT FAIRE PLAISIR A PHP, IL FAUT CHARGER LE CODE DE LA CLASSE ATTENDUE
    // ON A ETE MALIN
    // LE FICHIER A LE MEME NOM QUE LA CLASSE
    require_once "php/class/$parametre.php";

}

// CE SERA PHP QUI VA APPELER LA FONCTION chargerCodeClasse
spl_autoload_register("chargerCodeClasse");

```


## EVALUATIONS

CE VENDREDI 03 AVRIL    EVALUATION FRONT INDIVIDUELLE
                            SUJET IDENTIQUE (LIONEL)
                            A REALISER SUR LA JOURNEE
                            AVEC RENDU SUR GIT EN FIN DE JOURNEE
                            => HTML, CSS, JS/AJAX AU MINIMUM

LE VENDREDI 10 AVRIL    EVALUATION FULLSTACK INDIVIDUELLE
                            PRESENTER UN PROJET REALISE PENDANT LA SEMAINE (LIONEL)
                            2H PAR JOUR SUR 4 JOURS (LUNDI, MARDI, MERCREDI, JEUDI)
                            POUR LE REALISER
                            ET LE VENDREDI SOUTENANCE/PRESENTATION DU PROJET REALISE


OBJECTIF POUR SIMPLON:
LISTE DE COMPETENCES A EVALUER (BLANDINE DOIT VOUS ENVOYER CE DOCUMENT...)
=> IL FAUT POUVOIR DONNER UNE EVALUATION SUR TOUTES LES CASES A COCHER...
(3 NIVEAUX POSSIBLES: VERT, ORANGE, ROUGE)

BLANDINE EST EN TRAIN DE VOIR AVEC POLE EMPLOI POUR RAJOUTER QUELQUES JOURS DE FORMATION
=> SI CONFIRMATION DECALAGE DE DATE OFFICIELLE DE LA PARTIE GEREE AVEC POLE EMPLOI

LISTE DE PROJETS AVEC DES VRAIS PORTEURS DE PROJET
=> APRES MI-AVRIL
=> PRESENTATION POUR PRISE DE CONTACT AVEC LES PORTEURS DE PROJET



















