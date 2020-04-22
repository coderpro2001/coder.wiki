## JOUR 39

## LIENS

LIVESHARE

https://prod.liveshare.vsengsaas.visualstudio.com/join?2B790213CC788637B6B3BD6F93FB09CCD683

ZOOM

https://zoom.us/j/507377342?pwd=YUZISnJmMTBoM2U5bUlFR21nZEpUQT09


## QUESTIONS OU NOUVELLES A PARTAGER ?


    * On est en js, on veut écrire quelque chose sur la page html, on fait comment ? 

        // REGARDER LE CODE DANS revision-js/

        // MESSAGE DANS LE CAS OU ON A AUCUN RESULTAT
        if (tableauJSON.length == 0)
        {
            listeJSON.innerHTML = "DESOLE ON A AUCUN RESULTAT";
        }


    * Et c'est quoi la différence entre innertext et innerhtml et tu peux expliquer comment les utiliser ?

        // REGARDER LE CODE DANS revision-js/
        for(var a=0; a < tableauJSON.length; a++)
        {
            // ICI ON DOIT UTILISER innerHTML 
            // POUR QUE LE NAVIGATEUR PRENNE EN COMPTE LES BALISES HTML
            listeJSON.innerHTML += 
            `
                <article>
                    <h3>${tableauJSON[a].titre}</h3>
                    <h4>catégorie: ${tableauJSON[a].categorie}</h4>  
                    <p>${tableauJSON[a].contenu}</p>
                </article>
            `
        }
        // MESSAGE DANS LE CAS OU ON A AUCUN RESULTAT
        if (tableauJSON.length == 0)
        {
            // SI LA VALEUR EST DU TEXTE SIMPLE, ON PEUT UTILISER innerText
            listeJSON.innerText = "DESOLE ON A AUCUN RESULTAT";
        }

## PROGRAMME DU JOUR


09H45 - 11H00   WORDPRESS
11H15 - 12H30   PHP/JS ORIENTE OBJET
13H30 - 15H00   PROJET EN EQUIPE
15H00 - 15H30   CHECKPOINT D'AVANCEMENT DES PROJETS
15H30 - 15H45   PAUSE GOUTER               
16H00 - 17H30   TEMPS INDIVIDUEL
16H00 - 17H00   (REUNION BLANDINE, LONG-HAI, LIONEL)

NOTE: LUNDI DE PAQUES EST FERIE (13 AVRIL...)

## WORDPRESS DEV: BOUCLES MULTIPLES

IMPORTANT DANS WORDPRESS CAR CELA PERMET DE COMPOSER LE CONTENU D'UNE PAGE AVEC D'AUTRES CONTENUS
PAR EXEMPLE: DES ARTICLES D'UNE CERTAINE CATEGORIE

    ON UTILISE LA POO AVEC LA CLASSE WP_Query
    https://developer.wordpress.org/reference/classes/wp_query/


## CHAMPS PERSONNALISES

    LA FONCTIONNALITE QUI A TRANSFORME WORDPRESS EN CMS
    (Content Management System...)

    EXEMPLE:
    ON VEUT AJOUTER 
    * LA DATE POUR LES ARTICLES DANS LA CATEGORIE sport
    * LE PRIX POUR LES ARTICLES DANS LA CATEGORIE sea
    * LA DIFFICULTE POUR LES ARTICLES DANS LA CATEGORIE sucre


    ON PEUT ACTIVER LA FONCTIONNALITE DES CHAMPS PERSONNALISES DANS LA PARTIE ADMIN
    (... TROUVER LA CASE A COCHER BIEN PLANQUEE...)

    ET ENSUITE
    ON PEUT AJOUTER DES CLES ET DES VALEURS POUR CHAQUE ARTICLE

    ET ENFIN, ON PEUT AFFICHER CES INFORMATIONS EN RAJOUTANT DU CODE DANS LE THEME
    EN UTILISANT LA FONCTION post_custom

    https://developer.wordpress.org/reference/functions/post_custom/

            <h4>DATE DU MATCH: <?php echo post_custom("date-match") ?></h4>


## POUR ALLER PLUS LOIN: ADVANCED CUSTOM FIELDS (ACF)

    CHAMPS PERSONNALISES
    => EN ANGLAIS => CUSTOM FIELDS

    https://www.advancedcustomfields.com/

    VERSION GRATUITE
    ET VERSION PAYANTE (SOUVENT DES PROMOS...)

    * VERSION GRATUITE

    https://wordpress.org/plugins/advanced-custom-fields/


    * ON PEUT CREER DES CHAMPS PERSONNALISES PLUS SOPHISTIQUES QUE LA VERSION DE BASE AVEC WP

    * ET ON A UNE AUTRE FONCTION the_field

    https://www.advancedcustomfields.com/resources/the_field/


         <h4>AVEC WP ET CUSTOM FIELDS: <?php echo post_custom("prix") ?></h4>
         <h4>AVEC ACF: <?php the_field("prix") ?></h4>


    COMBO PUISSANT AVEC WORDPRESS:
    * DEVELOPPER LE THEME (COMPETENCES DEV FULLSTACK)
    * ADMIN WORDPRESS 
    * EXTENSION ACF

    => FORMULE QUE JE VOUS RECOMMANDE ;-p



## SECURITE AVEC WORDPRESS


    https://kinsta.com/fr/blog/securite-wordpress/

    UN SITE WORDPRESS EST TRES RAPIDEMENT ATTAQUE DES SA MISE EN LIGNE
    * LOGIN / MOT DE PASSE BIEN SECURISES
    * MISES A JOURS DE WP + SURTOUT DES EXTENSIONS ET DU THEME



## PHP+JS ORIENTE OBJET

LEVEL 4: PROJET CMS

POO ON A LE CHARGEMENT AUTOMATIQUE DE CLASSE

// https://www.php.net/manual/fr/function.spl-autoload-register.php

CRITERE SIMPLE POUR SAVOIR SI ON FAIT DE L'ORIENTE OBJET OU PAS
=> EN POO, LE CODE EST RANGE DANS UNE CLASSE














