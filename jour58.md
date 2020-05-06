# JOUR 58

## LIENS

LIVESHARE

https://prod.liveshare.vsengsaas.visualstudio.com/join?60A5932AD22672773A4B1FC4DB454AF0BD79

ZOOM

https://us02web.zoom.us/j/85874185446?pwd=WXZKOUJGRVJTMDU4bjc1eW1PZG5Cdz09


## NEWS / QUESTIONS


## PLANNING DE LA JOURNEE


    09H30 - 11H00 THEME ENFANT AVEC WORDPRESS
    11H00 - 11H15 PAUSE CAFE
    11H15 - 12H00 
    12H30 - 13H30 PAUSE DEJEUNER
    13H30 - 15H00 OPQUAST / PROJET CLIENT
    15H30 - 15H45 PAUSE GOUTER
    15H45 - 17H30 INDIVIUDEL

## THEMES ENFANTS AVEC WORDPRESS

    ON A VU LES 2 POSSIBILITES SUR LES THEMES
    * J'UTILISE UN THEME DEJA CODE
    * JE CODE MON THEME DE ZERO

    IL Y A UNE 3E POSSIBILITE QUI MELANGE LES 2 PREMIERES
    * THEME ENFANT

    PROBLEMATIQUE:
    SI ON UTILISE UN THEME DEJA CODE
    SOUVENT IL FAUT CHANGER SON CODE POUR OBTENIR LE RESULTAT DESIRE
    => SI ON MODIFIE DIRECTEMENT LE CODE DU THEME
    => DES QUE LE THEME EST MIS A JOUR, LA MODIFICATION SERA ECRASEE PAR LA MISE A JOUR

    => UNE SOLUTION (INCOMPLETE) PROPOSEE DANS WORDPRESS
    => CREER UN THEME ENFANT
    => ON VA CREER UN DOSSIER A PART POUR NOTRE CODE
        NOTRE CODE NE SERA PAS DANS LE DOSSIER DU THEME ET DONC NE SERA PAS ECRASE...
        MAIS MALHEUREUSEMENT, SI NOTRE CODE CONTIENT UNE PARTIE QUI DOIT ETRE MISE A JOUR
        => IL Y AURA UN PROBLEME DE DESYNCHRONISATION ENTRE NOTRE CODE ET LA DERNIERE VERSION DU THEME...
        => A VERIFIER A LA MAIN...


## POUR CREER UN THEME ENFANT

    ON COMMENCE COMME SI ON CREE UN THEME DE ZERO

    CREER UN SOUS-DOSSIER themes/monthemeenfant

    ET ENSUITE AJOUTER le fichier style.css

    https://developer.wordpress.org/themes/advanced-topics/child-themes/

    POUR CREER UN THEME ENFANT, IL FAUT AJOUTER UNE ANNOTATION DANS LE FICHIER style.css

```css
/**
    Template:     twentytwenty
    NOTE: C'EST LE NOM DU DOSSIER DU THEME PARENT
*/
```

    OK ON A MAINTENANT UN THEME ENFANT QU'ON PEUT ACTIVER


    MAIS IL SE PEUT QU'ON PERDE LE CSS
    => WORDPRESS PEUT BASCULER DU FICHIER style.css 
        DU THEME PARENT SUR LE FICHIER style.css DU THEME ENFANT


    https://developer.wordpress.org/themes/advanced-topics/child-themes/#3-enqueue-stylesheet

    (NOTE: CA PEUT ETRE UN MOYEN DE REMPLACER L'ANCIEN CSS...)

    CREER UN FICHIER functions.php
    ET AJOUTER LE CODE PROPOSE DANS LA DOC

```php
<?php

// https://developer.wordpress.org/themes/advanced-topics/child-themes/#3-enqueue-stylesheet

// JE CREE UNE FONCTION CALLBACK
function my_theme_enqueue_styles() {
 
    $parent_style = 'parent-style'; // This is 'twentyfifteen-style' for the Twenty Fifteen theme.
 
    wp_enqueue_style( $parent_style, get_template_directory_uri() . '/style.css' );
    wp_enqueue_style( 'child-style',
        get_stylesheet_directory_uri() . '/style.css',
        array( $parent_style ),
        wp_get_theme()->get('Version')
    );
}

// ET JE DEMANDE A WORDPRESS D'ACTIVER LA FONCTION QUAND IL ARRIVE SUR L'ETAPE/EVENEMENT wp_enqueue_scripts
// https://developer.wordpress.org/reference/functions/add_action/
add_action( 'wp_enqueue_scripts', 'my_theme_enqueue_styles' );


```


    SI ON CREE UN FICHIER AVEC LE MEME NOM DANS LE THEME ENFANT
    WORDPRESS VA PREFERER CHARGER CE FICHIER PLUTOT QUE CELUI DU THEME PARENT

    => PRIORITE AUX FICHIERS DU THEME ENFANT

    => MON CODE EST DANS UN DOSSIER A PART, IL NE SERA PAS ECRASE PAR UNE MISE A JOUR
















