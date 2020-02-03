## JOUR 4

## LIVE SHARE

    NOUVEAU LIVESHARE POUR CE LUNDI

    https://prod.liveshare.vsengsaas.visualstudio.com/join?6A7F0D1BDC9C3E86EE0ACF186D01D9DE1ADB


## HTML ET CSS

    RESUME DE L'EPISODE PRECEDENT

    VOUS AVEZ QUE POUR CREER DES PAGES WEB
    ON CODE EN HTML ET CSS

    LA BONNE SURPRISE EST QUE ON PEUT AVEC LE NAVIGATEUR WEB
    ALLER REGARDER LE CODE DE N'IMPORTE QUELLE PAGE
    => SOURCE D'INSPIRATION
    => NE PAS HESITER A PUISER DANS TOUTES LES PAGES WEB DISPONIBLES
    => ATTENTION AUX DROITS D'AUTEURS

    CHERCHER SUR GOOGLE free html5 template

    https://html5up.net/

    => DES DIZAINES DE MAQUETTES HTML ET CSS 
    => TRES BIEN POUR COMPRENDRE COMMENT CODER DE BELLES PAGES

    ATTENTION:
    LES METIERS DE WEB DESIGNERS ET WEB DEVELOPPERS SONT DIFFERENTS

    WEB DESIGNERS
    => UX User Experience
    => GRAPHISME
    => OUTILS: PHOTOSHOP, ILLUSTRATOR, AFFINITY, SKETCH, etc...
    => ILS NE CODENT PAS EN HTML ET CSS
    => CREATIVITE, ORIGINALITE

    WEB DEVELOPPER
    => INTEGRATION
    => integrateur PREND LES MAQUETTES ET IL CODE L'EQUIVALENT EN HTML ET CSS
    => TRADUCTION EN CODE

    VOTRE TRAVAIL EST DE CODER DE MANIERE A OBTENIR UNE PAGE WEB PROPRE
    => ON PARLE DE MARQUE "BLANCHE"
    => CODER DES PAGES ASSEZ NEUTRES
        POUR QUE LE GRAPHISTE PUISSE FACILEMENT AJOUTER SA TOUCHE PERSONNELLE

    UTILISER SANS HESITER L'OUTIL D'INSPECTEUR DES NAVIGATEURS
    (GOOGLE CHROME, FIREFOX, etc...)



## SERVEUR WEB LAMP

    Linux
    Apache
    MySQL/MariaDB
    Php

    => LA PLUPART DES OFFRES D'HEBERGEMENTS SONT AVEC CES TECHNOLOGIES (OPEN SOURCE ET GRATUIT...)

    LE PIEGE EST QUE DANS LE VRAI ORDRE CE N'EST LAMP

    LINUX => APACHE => PHP => MYSQL
    => EN VRAI ON DEVRAIT PLUTOT DIRE LAPM
        (MAIS CA SONNE MOINS BIEN...)

    Linux   => C'EST UN SYSTEME D'EXPLOITATION
    Apache  => C'EST UN PROGRAMME QUI RECOIT LES REQUETES DES NAVIGATEURS
        => C'EST APACHE QUI EST VRAIMENT LE SERVEUR WEB

    QUAND LE NAVIGATEUR DEMANDE CETTE URL

    https://simplon.coderpro.fr/wp-content/uploads/2020/01/pexels-photo-1181344-1980x1322.jpeg


    https://
    => LA NAVIGATEUR VEUT ALLER SUR INTERNET EN CRYPTE (HTTPS)


    simplon.coderpro.fr
    => ON REGARDE DANS L'ANNUAIRE DES NOMS DE DOMAINES
        QUEL EST L'ORDINATEUR SUR INTERNET QUI EST ASSOCIE AVEC NOM DE DOMAINE


    C'EST APACHE QUI VA CHERCHER LE FICHIER 
    ET QUI LE RENVOIE AU NAVIGATEUR

    /wp-content/uploads/2020/01/pexels-photo-1181344-1980x1322.jpeg


    FORMATION FULLSTACK
    * FRONT     HTML, CSS, JS
    * BACK      PHP, SQL


    MISSION DU JOUR:
        INSTALLER XAMPP

        https://www.apachefriends.org/fr/index.html

        PRENDRE LA DERNIERE VERSION STABLE
        (PRENDRE LA VERSION AVEC PHP7.4.x...)

## INSTALLATION DE XAMPP SUR LINUX UBUNTU

    https://doc.ubuntu-fr.org/xampp

    ALLER AVEC UN TERMINAL DANS LE BON DOSSIER
    ET LANCER LES COMMANDES

    sudo chmod +x xampp-linux-*-installer.run
    (APPUYER SUR ENTREE...)

    sudo ./xampp-linux-*-installer.run
    (APPUYER SUR ENTREE...)

    => AFFICHER UNE FENETRE D'INSTALLATION




    UNE FOIS INSTALLE

    VERIFIER QUE TOUT FONCTIONNE


    DANS LE NAVIGATEUR, ENTRER CETTE URL:

    http://localhost/


    CEUX SUR LINUX, VOUS DEVEZ AVOIR UN DOSSIER htdocs

    /opt/lampp/htdocs


    CEUX SUR WINDOWS

    C:/xampp/htdocs

    BIEN MEMORISER COMMENT RETROUVER CE DOSSIER htdocs
    CAR VOUS PASSER VOTRE VIE AVEC

    => DANS VISUAL STUDIO CODE, 
        VOUS ALLEZ OUVRIR CE DOSSIER htdocs


    CREER DANS htdocs UN SOUS-DOSSIER simplon

    CEUX SUR LINUX

    /opt/lampp/htdocs/simplon/


    CEUX SUR WINDOWS

    C:/xampp/htdocs/simplon/


    SUR UN VRAI PROJET:
    * LE DEVELOPPEUR CODE SUR SON ORDINATEUR
        * NAVIGATEUR
        * SERVEUR WEB (XAMPP)
        http://localhost/

        APACHE ASSOCIE LE DOSSIER htdocs/ 
        AVEC LA RACINE DU NOM DE DOMAINE http://localhost/

    http://localhost/simplon/jour4/index.html

        APACHE VA CHERCHER LE FICHIER index.html
        QUI DOIT ETRE DANS LES SOUS-DOSSIERS 
        /simplon/jour4/


    * ENSUITE, QUAND LE SITE EST PRET
        ON MET EN "PRODUCTION"
        ON VA TRANSFERER LE SITE "LOCAL" SUR LE VRAI HEBERGEMENT
        https://coderpro.fr/


    EXERCICE:

    QUELLE EST L'URL DANS LE NAVIGATEUR POUR AFFICHER LA PHOTO ?

    http://localhost/simplon/jour4/assets/img/smartphone-casse.jpg



## SITE STATIQUE: EXERCICE PRATIQUE POUR CET APRES-MIDI

    CREER UN SITE DE 3 PAGES

    DANS LE DOSSIER simplon/jour4/

    CONSEIL: 
        LES NOMS DE DOSSIERS ET FICHIERS
        EN minuscule 
        ET JAMAIS DE CARACTERE SPECIAL
        QUE DES LETTRES ET CHIFFRES 
        UTILISER COMME SEPARATEUR - 
        (TIRET HAUT DU 6...)


    CREER UN SITE 
    AVEC DES COLONNES 
    ET DES IMAGES

    LES FICHIERS CSS SERONT DANS UN SOUS-DOSSIER
    assets/css/
    LES FICHIERS IMAGES SERONT DANS UN SOUS-DOSSIER
    assets/img/

    SI TOUT SE PASSE BIEN
    LES 3 PAGES DE VOTRE SITE AURONT COMME URL COMPLETES
    DANS LE NAVIGATEUR

    http://localhost/simplon/jour4/index.html
    http://localhost/simplon/jour4/services.html
    http://localhost/simplon/jour4/contact.html


### LES FORMATS D'IMAGES POUR LE WEB

    jpg     => PAS DE TRANSPARENCE
    png     => PEUT AVOIR DE LA TRANSPARENCE
    gif     => PEUT AVOIR DE LA TRANSPARENCE ET ANIMATION
    svg     => VECTORIEL



### ARBORESCENCE QU'ON MET EN PLACE


    jour4
    ├── assets
    │   ├── css
    │   │   └── style.css
    │   └── img
    │       ├── equipe.jpg
    │       └── smartphone-casse.jpg
    └── index.html


## ANTISECHES HTML, CSS

    LA LISTE DES PROPRIETES CSS EST TRES LONGUE
    (PLUSIEURS CENTAINES...)
    
    https://css-tricks.com/almanac/properties/


    https://htmlcheatsheet.com/css/



















































