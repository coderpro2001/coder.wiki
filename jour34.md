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
    11H15 - 12H30   PHP ORIENTE OBJET / AJAX
    13H30 - 14H30   PROJET EQUIPE
    14H30 - 15H00   POINT D'AVANCEMENT PROJET
    15H00 -         REUNION AVEC BLANDINE (LONG-HAI ET LIONEL)
    15H00 - 17H30   INDIVIDUEL

## THEME WORDPRESS (WORDPRESS COMME FRAMEWORK)

    ON PEUT INSTALLER UNE EXTENSION POUR MIEUX COMPRENDRE LES TEMPLATES DU THEME

    WHAT THE FILE
    VA DONNER LES FICHIERS DU THEME QUI SONT UTILISES 
    COMME TEMPLATE POUR AFFICHER UNE PAGE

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



<?php 
// Example argument that defines three posts per page. 
$args = array( 'posts_per_page' => 3 ); 
 
// Variable to call WP_Query. 
$the_query = new WP_Query( $args ); 
 
if ( $the_query->have_posts() ) : 
    // Start the Loop 
    while ( $the_query->have_posts() ) : $the_query->the_post(); 
        the_title(); 
        the_excerpt(); 
    // End the Loop 
    endwhile; 
else: 
// If no posts match this query, output this text. 
    _e( 'Sorry, no posts matched your criteria.', 'textdomain' ); 
endif; 
 
wp_reset_postdata(); 
?>

## BALISE img ET ATTRIBUT srcset

    WORDPRESS VA CREER PLUSIEURS IMAGES DE DIFFERENTES TAILLES POUR CHAQUE IMAGE UPLOADE
    
    POUR OPTIMISER L'AFFICHAGE DES IMAGES SUIVANT LA TAILLE DES ECRANS
    ON PEUT UTILISER L'ATTRIBUT srcset
    ...

https://www.alsacreations.com/article/lire/1621-responsive-images-srcset.html

















