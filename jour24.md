## LIEN LIVESHARE POUR CE LUNDI APRES-MIDI

NOUVEAU LIEN POUR CET APRES-MIDI

https://prod.liveshare.vsengsaas.visualstudio.com/join?80EB2AF748FF0554DBD206A16D1B3F9F0DCB


## LIEN ZOOM

https://zoom.us/j/632282264?pwd=WStCWUxzR1VVbnpzMmlCOHlJbWREZz09


## RESUME EPISODE PRECEDENT

LA SEMAINE DERNIERE, ON A AVANCE SUR LE PROJET blog

ON AVANCE SUR LE CRUD
Create
Read
Delete
=> Update

ET ON A AUSSI TRAVAILLE SUR LES FONCTIONS EN PHP...

ON FAIT LA PAUSE A 11H...

ET LE REPAS DU MIDI A 12H30 - 13H30


## MODELISATION

VOUS ALLEZ CREER DIFFERENTES TABLES SQL
ET VOUS ALLEZ DEVOIR CREER DES CODES CRUD SUR CHAQUE TABLE SQL
=> C'EST VOTRE VIE DE DEVELOPPEUR


## SQL UPDATE

    https://sql.sh/cours/update


    UPDATE client
    SET rue = '49 Rue Ameline',
    ville = 'Saint-Eustache-la-Forêt',
    code_postal = '76210'
    WHERE id = 2

    POUR NOTRE TABLE articles

    UPDATE `articles` 
    SET 
    `titre` = 'modif titre' 
    WHERE 
    `articles`.`id` = 23;

    VERSION SIMPLIFIEE

    UPDATE articles 
    SET 
    titre = 'modif titre' 
    WHERE 
    id = 23;

    POUR SE PROTEGER DES INJECTIONS SQL, ON VA UTILISER DES TOKENS POUR MARQUER LES EMPLACEMENTS DE VALEURS

    UPDATE articles 
    SET 
    titre = :titre 
    WHERE 
    id = :id;

## SI VOUS VOULEZ CREER D'AUTRES CRUD

    ON PEUT GARDER LA MEME BASE DE DONNEES (blog)

    SUR LA PAGE contact.php

    ON PEUT AJOUTER UN FORMULAIRE DE CONTACT
    => TABLE SQL contact
        id          INT         INDEX=primary   A_I
        nom         VARCHAR(160)
        email       VARCHAR(160)
        message     TEXT

    => CODER UN CRUD SUR LA TABLE contact


    SI ON PROPOSE UNE INSCRIPTION OU UNE GESTION D'UTILISATEUR
    => TABLE SQL user
        id          INT         INDEX=primary   A_I
        login       VARCHAR(160)
        email       VARCHAR(160)
        password    VARCHAR(160)
        level       INT

    => CODER UN CRUD SUR LA TABLE user

    ...

## ET IL Y A TOUJOURS DES EXERCICES EN PHP (ET FAISABLES AUSSI EN JS...)

## POUR CET APRES-MIDI...

    * FAIRE UN CRUD (OU PLUSIEURS...)
    HTML
    CSS
    JS
    PHP
    SQL

    ET ENSUITE POUR ALLER PLUS LOIN...

    * CREER DES FONCTIONS...


    POUR DEBUG... DANS L'ORDRE...

    * PUSHER VOTRE CODE SUR VOTRE REPO GITHUB 
        ET ME DONNER LE LIEN DE VOTRE REPO...
    
    * FAIRE UNE CAPTURE D'ECRAN ET LA PARTAGER AVEC DISCORD
    
    * FAIRE UN LIVESHARE DE VOTRE VSCODE...

## ETAPES POUR CREER UN PAGE ADMIN (CRUD)

    CONSEIL:
    CODER EN MELANGEANT LES LANGAGES AU DEBUT
    POUR MIEUX COMPRENDRE LES INTERACTIONS ENTRE LES LANGAGES
    ET ENSUITE QUAND ON A UNE VERSION QUI FONCTIONNE 
    ALORS ON PEUT L'AMELIORER EN DECOUPANT

    * CREATE
        FORMULAIRE EN HTML ET CSS
        AJOUTER LE CODE PHP DE TRAITEMENT DU FORMULAIRE
        CREER LE CODE SQL POUR INSERER UNE LIGNE DANS LA TABLE SQL 

    * READ
        CODER LE HTML ET CSS
        AJOUTER LE CODE PHP POUR AFFICHER LES INFOS AVEC LES BALISES POUR UNE TABLE HTML
        CREER LE CODE SQL POUR LIRE LES LIGNES DANS LA TABLE SQL

    * DELETE
        AJOUTER LE FORMULAIRE EN HTML ET CSS
        AJOUTER LE CODE PHP DE TRAITEMENT DU FORMULAIRE
        CREER LE CODE SQL POUR DELETE UNE LIGNE DANS LA TABLE SQL 

    * UPDATE
        AJOUTER LE FORMULAIRE EN HTML ET CSS
        AJOUTER LE CODE PHP DE TRAITEMENT DU FORMULAIRE
        CREER LE CODE SQL POUR UPDATE UNE LIGNE DANS LA TABLE SQL 


## GIT ET LOGIN/MOT DE PASSE

    OUVRIR AVEC L'EXPLORATEUR LE FICHIER
    .git/config

    DANS CE FICHIER, IL Y A UNE LIGNE AVEC L'URL DE VOTRE REPOSITORY
    https://github.com/coderpro2001/coder

    ON PEUT RAJOUTER LE LOGIN ET MOT DE PASSE DIRECTEMENT DANS L'URL

    https://LOGIN:MOTDEPASSE@github.com/coderpro2001/coder


    https://stackoverflow.com/questions/10054318/how-do-i-provide-a-username-and-password-when-running-git-clone-gitremote-git




## OPERATEUR COALESCENT

    DEPUIS PHP7+

    https://www.php.net/manual/fr/migration70.new-features.php

    L'opérateur Null coalescent 
    L'opérateur Null coalescent (??) a été ajouté comme un sucre syntaxique pour les cas de besoin le plus commun d'utiliser une troisième conjonction avec la fonction isset(). Il retourne le premier opérande s'il existe et n'a pas une valeur NULL; et retourne le second opérande sinon.

    // ON RECUPERE L'INFO ENVOYEE PAR LE NAVIGATEUR
    // MAIS SI LE NAVIGATEUR N'A PAS ENVOYE CETTE INFO
    // ALORS ON PREND LA VALEUR PAR DEFAUT "" (TEXTE VIDE) 
    $nom = $_REQUEST["nom"] ?? "";


## RESUME DE LA JOURNEE


    * PROBLEMES DE CONNEXION VIDEO/AUDIO
    * PROBLEMES DE MATERIEL (2 ECRAN/SOURIS)
    * PROBLEMES DE SUIVI AVEC LIVESHARE
    * PASSER SUR YOUTUBE LIVE OU TWITCH PLUTOT QUE ZOOM ?
    * AMELIORER LA STRUCTURE DU COURS ?
    * RALENTIR LE RYTHME
    
        

















