## JOUR 5

## LIEN LIVE SHARE

    LIVESHARE DU MARDI

    https://prod.liveshare.vsengsaas.visualstudio.com/join?22CE3ACB734D5CB7892E77FF6A2626F2BEFA

    CONSEIL AVEC VSCODE:
    OUVRIR UN FENETRE (WINDOW) POUR LE LIVESHARE
    OUVRIR UNE 2E FENETRE POUR VOTRE DOSSIER simplon

## RESUME DE L'EPISODE PRECEDENT

    LA SEMAINE DERNIERE, ON A LOUE UN HEBERGEMENT AVEC IONOS
    LA PLUPART DES HEBERGEMENTS PROPOSENT UN SERVEUR WEB LAMP

    AVEC LAMP, ON A INSTALLE PHP
    ET C'EST TOUJOURS UNE TECHNOLOGIE MAJORITAIRE POUR CREER DES SITES INTERNET

    https://trends.builtwith.com/framework/PHP

    exemple: 
    WordPress est un code PHP
    facebook.com
    wikipedia.org
    => SITES CONSTRUITS AVEC PHP

    ON EST EN TRAIN DE COMPLETER LES OUTILS POUR DEVELOPPEURS...
    VSCODE POUR CODER
    LAMPP POUR POUVOIR SIMULER UN HEBERGEMENT
    MISSION DU JOUR: CREER UN REPOSITORY GITHUB POUR TRAVAILLER AVEC...


## GIT

    LE DEVELOPPEUR A BESOIN DE GARDER DES SAUVEGARDES DE SON CODE
    (PERMET DE REVENIR EN ARRIERE SI ON S'EST TROMPE...)

    ET ON A BESOIN QUAND TRAVAILLE EN EQUIPE DE PARTAGER FACILEMENT LE CODE DU PROJET


    ON VA PASSER PAR LA PLATEFORME github.com
    github.com A ETE RACHETE PAR MICROSOFT
    ET VSCODE EST AUSSI DEVELOPPER PAR MICROSOFT
    => DANS VSCODE, LA GESTION DE git EST DEJA EN PLACE


## POUR LINUX

    TEST: OUVRIR UN TERMINAL 
    ET ENTRER LA LIGNE DE COMMANDE git

    SI LA REPONSE C'EST "commande git non trouvée"

    SI ON DOIT INSTALLER git
    ENTRER LA LIGNE DE COMMANDE

    sudo apt install git

## POUR WINDOWS


    TEST: OUVRIR UN TERMINAL 
    ET ENTRER LA LIGNE DE COMMANDE git

    SI LA REPONSE C'EST "commande git non trouvée"

    SI IL FAUT INSTALLER GIT
    ALLER SUR LE SITE ET TELECHARGER LE FICHIER D'INSTALLATION

    https://git-scm.com/



## CREER UN COMPTE SUR github.com

    https://github.com/

    CREER SON COMPTE
    ET SE CONNECTER A SON COMPTE github.com

    SI ON A BIEN CREE SON COMPTE, ON PEUT ACCEDER A SON ESPACE github.com AVEC UNE URL COMME CA:

    https://github.com/testlonghai



    CREER UN REPOSITORY SUR github.com
    ET ENSUITE PRENDRE L'URL EN HTTPS
    ET ENTRER LA LIGNE DE COMMANDE DANS LE TERMINAL VSCODE

    git clone https://github.com/testlonghai/projet.git


    ON A DANS NOTRE DOSSIER simplon UN DOSSIER projet
    ON VA CODER DANS LE DOSSIER projet
    ET ENSUITE, ON VA CREER DES SAUVEGARDES
    ET ENSUITE, ON VA TRANSFERER CES SAUVEGARDES SUR github.com


    POUR CONFIGURER GIT 

    OUVRIR UN TERMINAL DANS LE DOSSIER projet
    2 MANIERES:
    * CLIQUER SUR LE DOSSIER projet ET DANS LE MENU CONTEXTUEL
    OUVRIR Open in Terminal
    * DANS LE MENU DE VSCODE Terminal / New Terminal
        ET ENSUITE CHANGER DE DOSSIER
        cd projet

    UNE FOIS QUE LE TERMINAL EST DANS LE BON DOSSIER

    git config user.name testlonghai

    git config user.email testlonghai@applh.com

    REUSSIR A OUVRIR LE FICHIER .git/config
    => PAS POSSIBLE AVEC VSCODE
    => PASSER VOTRE EXPLORATEUR DE FICHIER
    
    ENSUITE MODIFIER LE FICHIER .git/config

    	url = https://votreusernamegit:VOTREMOTDEPASSE@github.com/testlonghai/projet.git


## ETAPES DE DEVELOPPEMENT


    POUR LES PROCHAINES SEMAINES
    ON VA TRAVAILLER DANS LE DOSSIER simplon/projet/

    ET VOUS ALLEZ VERIFIER SUR VOTRE SERVEUR WEB LOCAL (XAMPP) QUE VOTRE CODE FONCTIONNE
    ENSUITE, VOUS ALLEZ SAUVEGARDER VOTRE CODE EN FAISANT UN commit
    ET ENSUITE, VOUS ALLEZ PUBLIER VOTRE CODE SUR github.com
    ENSUITE, ON POURRA SUR LE VRAI HEBERGEMENT (coderpro.fr) RECUPERER VOTRE CODE DEPUIS github.com


## EXERCICE PRATIQUE POUR CET APRES-MIDI

    CREER UN DOSSIER simplon/projet/jour5/
    ET AJOUTER 3 FICHIERS POUR CREER UN SITE DE 3 PAGES
    simplon/projet/jour5/index.html
    simplon/projet/jour5/services.html
    simplon/projet/jour5/contact.html


    TRAVAIL EN PLUS: 
    FAIRE DES SAUVEGARDES A CHAQUE ETAPE IMPORTANTE
    (commit => ajouter un message explicatif et Ctrl-Entrée)

    ET ENSUITE, FAIRE DES SYNCHRO (Menu => Sync)
    POUR ENVOYER SON CODE SUR github.com

    (Sync FAIT D'ABORD UN pull ET ENSUITE UN push...)


## URL COMPLETE, ABSOLUE, RELATIVE


    URL COMPLETE

    http://localhost:81/simplon/projet/jour5/index.html

    URL ABSOLUE
    /simplon/projet/jour5/index.html

    SI JE VEUX CHARGER UN FICHIER CSS
    URL COMPLETE
    http://localhost:81/simplon/projet/jour5/assets/css/style.css

    URL ABSOLUE (SANS NOM DE DOMAINE)
    /simplon/projet/jour5/assets/css/style.css

    URL RELATIVE PAR RAPPORT A index.html
    (ON PART DU DOSSIER QUI CONTIENT index.html)
    assets/css/style.css


















