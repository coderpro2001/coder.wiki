# JOUR 60

## LIENS

LIVESHARE

https://prod.liveshare.vsengsaas.visualstudio.com/join?7DF7D396B7D47A3B5B9D55542733FB60F895

ZOOM

https://us02web.zoom.us/j/88355862790?pwd=SThPRkI1RFV3SEE2L01SMEgxT3IzUT09


## QUESTIONS / NEWS 

PROJET CLIENT
OPQUAST
CMS POO ZERO (LOGIN, ADMIN, UPLOAD EN POO, ...) => ADMIN A RAJOUTER POUR AVOIR UN CMS PLUS USER FRIENDLY
EXOS EN POO
DOSSIER PROFESSIONNEL (POUR LA CERTIFICATION...)
WORDPRESS, DIVI, THEME ENFANT, WOOCOMMERCE
AUTRES ?

## PLANNING DE LE JOURNEE

    09H30 - 11H00 CMS POO LOGIN
    11H00 - 11H15 PAUSE CAFE
    11H15 - 12H30 
    12H30 - 13H30 PAUSE DEJEUNER
    13H30 - 15H30 OPQUAST / PROJET CLIENT (14H REUNION LH AVEC BLANDINE ET LIONEL)
    15H30 - 15H45 PAUSE GOUTER
    15H45 - 17H30 INDIVIDUEL


## DIVI ET WOOCOMMERCE


    DIVI A ETENDU LES POSSIBILITES DE PERSONNALISATION AVEC WOOCOMMERCE

    https://www.elegantthemes.com/documentation/divi/ecommerce-divi/

    https://www.elegantthemes.com/documentation/divi/divi-woocommerce-modules/

    https://www.youtube.com/watch?v=w5QFWDGG2lI


## LOGIN 


CREER UNE TABLE SQL POUR GERER LES UTILISATEURS

    TABLE SQL user
        id          INT             INDEX=PRIMARY       A_I
        login       VARCHAR(160)
        email       VARCHAR(160)
        password    VARCHAR(160)
        level       INT

    ON VA DISTINGUER DES NIVEAUX D'UTILISATEUR
        level   0       => INSCRITE MAIS PAS ACTIF
                10      => INSCRIT ET ACTIF
                100     => ADMIN


    SECURITE:
        RGPD    => IL FAUT HASHER LES MOTS DE PASSE DES user
        https://www.cnil.fr/fr/securite-chiffrer-garantir-lintegrite-ou-signer

    ATTENTION: LE DEVELOPPEUR (ENTREPRISE QUI DEVELOPPE) EST RESPONSABLE PENALEMENT
    
    https://www.php.net/manual/fr/function.password-hash.php

    https://www.php.net/manual/fr/function.password-verify.php


    ENCHAINEMENT DE VERIFICATION
        LE VISITEUR VA FOURNIR email ET password
        ON VA UTILISER email POUR TROUVER LA LIGNE CORRESPONDANTE DANS LA TABLE
        AVEC LA BONNE LIGNE, ON VA RECUPERER LE password (HASHE)
        ET ON VA VERIFIER SI LE password FOURNI PAR LE VISITEUR CORRESPOND AU password HASHE
        ET SI OUI, ON VA RECUPERER LE level DU USER TROUVE...

    => SCENARIO EN READ
    => LECTURE DANS LA BASE DE DONNEES

    SELECT * FROM user
    WHERE email = :email


