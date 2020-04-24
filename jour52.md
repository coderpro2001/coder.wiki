# JOUR 52

## LIENS


LIVESHARE

https://prod.liveshare.vsengsaas.visualstudio.com/join?A1651F2E24A71636167746E0E26FBE173F5B

ZOOM

https://zoom.us/j/91939212127?pwd=bHRjNEZIeURBcURZVkRnQ2tQVVNNdz09


## QUESTIONS / NEWS / ...


## PLANNING DE LA JOURNEE

    09H30 - 11H00 WORDPRESS
    11H00 - 11H15 PAUSE
    11H15 - 12H30 WORDPRESS
    12H30 - 13H30 DEJEUNER
    13H30 - 15H30 OPQUAST
    15H30 - 15H45 GOUTER
    15H45 - 17H30 INDIVIDUEL

## WORDPRESS

    * FORCER UN MOT DE PASSE DANS LA BASE DE DONNEES
    * JAVASCRIPT DANS UN THEME CODE PAR UNE AUTRE PERSONNE OU UN THEME QU'ON CODE
    * CREER UN THEME

### MOT DE PASSE HASHE


    Zakaria,2003
    => WORDPRESS STOCKE LE HASH DU MOT DE PASSE
    => IMPOSSIBLE A DECRYPTER (BUT DU HASHAGE...)
    $P$BqL.Q1EaP5pqYkjWBv0LHUAfbmG7OR1

    => RGPD
    => MAINTENANT C'EST LEGALEMENT OBLOGATOIRE
    => PARTIE DE LA SECURITE DONT LE DEVELOPPEUR EST RESPONSABLE


    testmdp,2004
    => WORDPRESS A HASHE LE MOT DE PASSE DANS LA BDD...
    $P$BwqlLt7dT/Sagd9g37zCb6ESujvYbb0

    * LA FONCTION QUE WORDPRESS UTILISE

    https://developer.wordpress.org/reference/functions/wp_hash_password/


    QUI UTILISE UNE CLASSE PasswordHash
    QUI EST wp-includes/class-phpass.php

    NOTE: EN PHP, ON POURRA UTILISER LES FONCTIONS 
    password_hash ET password_verify

    https://www.php.net/manual/fr/function.password-hash.php

    https://www.php.net/manual/fr/function.password-verify.php


## JS DANS UN THEME CODE PAR MOI

    ON UTILISE LA FONCTION 
    get_template_directory_uri

https://developer.wordpress.org/reference/functions/get_template_directory_uri/

    ET ON AJOUTE DANS LE FICHIER footer.php

```php
    <!-- SI ON VEUT RANGER LE FICHIER JS DANS montheme/assets/js/ -->
    <script src="<?php echo get_template_directory_uri() ?>/assets/js/moncode.js"></script>

```

## WORDPRESS

### CREER SON THEME WORDPRESS

    SI ON CREE SON THEME
    => ON UTILISE WORDPRESS EN MODE FRAMEWORK
            CONTRAINTES DANS L'ORGANISATION DES FICHIERS
            MAIS DONNE ACCES A LA BIBLIOTHEQUE DE CODE

    WORDPRESS EST UN CMS
        FRAMEWORK
        + BACK-OFFICE        

    CREER UN NOUVEAU DOSSIER
    wp-content/themes/montheme2/

    ET ENSUITE AJOUTE LE FICHIER (OBLIGATOIRE DE LE LAISSER ICI...)
    wp-content/themes/montheme2/style.css

    ET ENSUITE AJOUTE LE FICHIER 
    wp-content/themes/montheme2/index.php

    => VOILA ON A UN THEME WORDPRESS ;-p
    => ON PEUT ACTIVER NOTRE THEME...
    => FACILITE POUR DEMARRER => AVANTAGE DANS LE MONDE WORDPRESS

    ON PEUT COMMENCER A CODER DU HTML DANS index.php
    => WORDPRESS LAISSE COMPLETEMENT LA MAIN AU THEME POUR LE CODE HTML

    ENSUITE ON VA PROGRESSIVEMENT AJOUTER DU CODE DE WP
    POUR UTILISER LES FONCTIONS DE WP...

    wp_head
    wp_footer

    * AJOUTER DES CLASSES DANS LA BALISE body

    <body <?php body_class() ?>>

    https://developer.wordpress.org/reference/functions/body_class/


    ET ENSUITE, ON A SOUVENT BESOIN D'AJOUTER DU CSS, DU JS, DES IMAGES, etc...

    <link rel="stylesheet" href="<?php echo get_template_directory_uri() ?>/style.css">

    <script src="<?php echo get_template_directory_uri() ?>/assets/js/app.js"></script>

    <img src="<?php echo get_template_directory_uri() ?>/assets/img/photo1.jpg" alt="photo1">


### AFFICHER UN MENU AVEC WORDPRESS


    ET ENSUITE AJOUTE LE FICHIER 
    wp-content/themes/montheme2/functions.php

```php
// JE VAIS DECLARER LES NOMBRE DE ZONES D'AFFICHAGE POUR LES MENUS
$locations = [
    "primary"       => "MENU PRINCIPAL DE MON THEME",
    "secondary"     => "MENU SECONDAIRE DE MON THEME",
];
// FONCTION DE WORDPRESS QUI ENREGISTRE LES DECLARATION DES MENUS
// https://developer.wordpress.org/reference/functions/register_nav_menus/
register_nav_menus( $locations );
```

    ET DANS index.php

```php

        <nav>
            <?php wp_nav_menu([ "theme_location" => "primary" ]) ?>
        </nav>
```

### AJOUTER LA BOUCLE WORDPRESS

    POUR AFFICHER LE CONTENU DE CHAQUE PAGE
    ON VA AJOUTER LE CODE DE LA BOUCLE

    https://developer.wordpress.org/themes/basics/the-loop/

```php
<?php 
if ( have_posts() ) : 
    while ( have_posts() ) : the_post(); 
        // Display post content
    endwhile; 
endif; 
?>

```
    SOUVENT ON VA RENCONTRER CE TYPE DE CODE

```php

<?php if ( have_posts() ) : ?>
    <?php while ( have_posts() ) : the_post(); ?>
    
        <article>
            <h2><?php the_title() ?></h2>
            <div><?php the_content() ?></div>
        </article>

    <?php endwhile; ?> 
<?php endif; ?>

```
