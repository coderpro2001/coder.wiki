## ESSAI LIVE SHARE

    CLIQUER SUR LE NOUVEAU LIEN POUR OUVRIR LIVESHARE


    https://prod.liveshare.vsengsaas.visualstudio.com/join?7B5D95C7A36F629E6DABC8FD134B5C873059



    HORAIRES
    09H30   DEMARRAGE
    11H00   PAUSE
    12H30   DEJEUNER
    13H30   REPRISE
    15H30   PAUSE
    17H30   FIN DE JOURNEE


## RESUME DE L'EPISODE PRECEDENT


    INFORMATIQUE
    => ORDINATEURS
    =>      PROCESSEURS     (CPU+GPU)
            MEMOIRE VIVE    (RAM)
            DISQUE DUR      (STOCKAGE)

    RESEAU INTERNET
            UN ENSEMBLE D'ORDINATEURS CONNECTES
            => ILS PEUVENT COMMUNIQUER LES UNS AVEC LES AUTRES
            => ENVOYER DES MESSAGES ET RECEVOIR DES MESSAGES

    SUR LE RESEAU INTERNET, CHAQUE ORDINATEUR A UNE ADRESSE IP
    => IDENTIFIANT UNIQUE POUR LES DISTINGUER
    (COMME VOUS, VOUS AVEZ UN NUMERO DE TELEPHONE...)

    => COMME UNE ADRESSE IP C'EST COMPLIQUE A RETENIR
    => ON A RAJOUTE UN ANNUAIRE DES NOMS DE DOMAINE
            monsite.fr
            lemonde.fr
            google.com
    => PLUS FACILE A RETENIR POUR LES ETRES HUMAINS
    => ET ON PAIE (A L'ANNEE) POUR ETRE DANS CET ANNUAIRE INTERNATIONAL
    => L'ANNUAIRE PERMET D'ASSOCIER UN NOM DE DOMAINE A UNE ADRESSE IP

    EN 2020, LE PLUS FACILE C'EST DE LOUER UN PACK
    NOM DE DOMAINE + HEBERGEMENT
    (PRIX COURANT: ENTRE 50-100 EUROS/AN...)

    HEBERGEMENT => UN ESPACE SUR UN ORDINATEUR CONNECTE A INTERNET
    LES ORDINATEURS DES HEBERGEURS SONT DANS DES DATACENTERS
    (CONSOMMATION ELECTRIQUE D'UNE VILLE...)


    SUR UN ORDINATEUR, ON A DES DOSSIERS ET DES FICHIERS
    => ON VA ASSOCIER LE NOM DE DOMAINE jour2.coderpro.fr
        AVEC UN DOSSIER SUR MON HERBERGEMENT jour2.coderpro.fr

    SI JE RAJOUTE UN FICHIER photo.jpg
    => JE VIENS DE RENDRE PUBLIC CE FICHIER SUR INTERNET

    UN VISITEUR QUI VEUT VOIR CE FICHIER VA UTILISER UN NAVIGATEUR WEB
    (GOOGLE CHROME, FIREFOX, ETC...)

    => DANS LE NAVIGATEUR WEB, VOUS ENTREZ UNE URL
        (L'ADRESSE WEB...)

        https://jour2.coderpro.fr/photo.jpg

        https://jour2.coderpro.fr/livre.txt


    https://        => JE VEUX NAVIGUER SUR INTERNET EN CRYPTE
    HTTP
    HyperText Transfer Protocol

    HyperText       
    => HyperText Markup Language (HTML)
        (VOS PROCHAINES SEMAINES...)

    Tranfer Protocol
    => COMMENT UN NAVIGATEUR ET UN HEBERGEMENT COMMUNIQUENT
        POUR ECHANGER DES FICHIERS


    HTTPS
    HyperText Transfer Protocol Secure
    => CRYPTE LES MESSAGES ENTRE LE NAVIGATEUR ET L'HEBERGEMENT

    EN 2020, DANS VOTRE PACK D'HEBERGEMENT 
    VERIFIER QUE VOUS AVEZ AUSSI
    UN CERTIFICAT SSL
    => PERMET DE NAVIGUER EN https


    jour2.coderpro.fr   
    => NOM DE DOMAINE POUR ALLER CHERCHER LE BON ORDINATEUR SUR INTERNET


    /livre.txt
    => CHEMIN SUR L'HEBERGEMENT POUR ALLER TROUVER LE BON FICHIER
    => / SEPARATEUR DE DOSSIER


    SI JE CREE UN SOUS-DOSSIER 2020
    ET QUE JE RANGE LE FICHIER plage.jpg DEDANS
    QUELLE EST L'URL QUE DOIT UTILISER LE VISITEUR POUR VOIR LA PHOTO ?

        https://jour2.coderpro.fr/2020/plage.jpg


    VOCABULAIRE

    URL
    Uniform Resource Locator
    => PERMET DE CHERCHER UN FICHIER SUR INTERNET DE MANIERE PRECISE

        https://jour2.coderpro.fr/2020/plage.jpg


    HISTORIQUEMENT (PLUS DE 40 ANS...)
    ON AVAIT DES ECRANS RIDICULES...
    ON POUVAIT AFFICHER DU TEXTE SUR CES PETITS ECRANS
    => LES UNIVERSITAIRES AVAIENT BESOIN D'ECHANGER DES DOCUMENTS TEXTES

    ILS UTILISAIENT ftp
    File Transfer Protocol

    ftp://universite23.fr/labo12/chercheur34/document.txt

    QUAND LES ECRANS SE SONT AMELIORES
    (PLEIN DE COULEURS, PLEIN DE PIXELS...)
    COULEURS => 16 Millions de couleurs
    PIXELS FULL HD => 2 Millions de pixels (1920x1080)
    => LES UTILISATEURS ONT VOULU UN OUTIL 
        QUI PUISSE AFFICHER DES DOCUMENTS PLUS JOLIS

    => NAVIGATEURS WEB
    => ON VA POUVOIR AFFICHER DU CONTENU MULTIMEDIA 
        DIRECTEMENT DANS LE NAVIGATEUR

    CA NOUS AMENE AU HTML
    HyperText Markup Language

    => ON VEUT POUVOIR AFFICHER DU TEXTE 
        AVEC DES GRAPHISMES 
        ET DE LA MISE EN PAGE


    HTML => PRINCIPE DE LA DICTEE

    SI VOUS ENTENDEZ 
        BONJOUR VIRGULE ALLER A LA LIGNE ET ENSUITE ECRIVEZ COMMENT CA VA ?

    VOUS ECRIVEZ
        BONJOUR,
    COMMENT CA VA ? 

    => ON A TRANSFORME LE MOT VIRGULE EN CARACTERE ,

    DANS LE HTML, DANS LE TEXTE, IL Y A DU TEXTE QU'ON VA ECRIRE TEL QUEL
    ET DU TEXTE QUI SERA TRANSFORME EN CARACTERES GRAPHIQUES

    => HyperText
    => TEXTE QUI NE SERA PAS AFFICHE TEL QUEL DANS LE NAVIGATEUR

    <h1>titre</h1>
    RESULTAT:
    titre
    (AFFICHE EN GRAS)
    les balises <h1></h1> ONT SERVI A DONNER DES INSTRUCTIONS DE MISE EN PAGE AU NAVIGATEUR
    BALISE OUVRANTE => DEBUT SELECTION          <h1>
    BALISE FERMANTE => FIN DE LA SELECTION      </h1>
    (AVEC UN / EN PLUS...)



        https://jour2.coderpro.fr/page.html


    EN HTML, ON CREE DES FICHIERS AVEC L'EXTENSION .html
    (.htm PEUT AUSSI SE RENCONTRER MAIS PLUS RARE...)

    ET DANS UN FICHIER HTML
    ON VA MELANGER DU TEXTE POUR LES VISITEURS
    ET DU CODE POUR LE NAVIGATEUR
    => DIFFICILE A LIRE POUR UN ETRE HUMAIN
    => VOTRE TRAVAIL DE DEVELOPPEUR

    HyperText   => CODE POUR LE NAVIGATEUR
    Markup      => BALISE
    Language    => LANGAGE

    PRINCIPE DU HTML
    ON SELECTIONNE DES ZONES AVEC DES BALISES OUVRANTES ET FERMANTES
    (PENSER AU CODE DE LA ROUTE ET AUX PANNEAUX DE DEBUT DE LIMITATION ET FIN DE LIMITATION DE VITESSE)

    LA VERSION ACTUELLE DU HTML EST HTML5 
    => HTML VERSION 5
    => ON A UNE LISTE DE BALISES QU'ON PEUT UTILISER
    => (ON NE PEUT CREER NOS BALISES EN PLUS...)

    DANS LA VERSION ANCIENNE HTML VERSION 4
    => LA LISTE DES BALISES AUTORISEES EST DIFFERENTE

    AVEC HTML5,
    ON A DES REGLES ASSEZ PRECISES SUR L'UTILISATION DES BALISES
    (ON NE PEUT PAS UTILISER N'IMPORTE QUELLE BALISE N'IMPORTE OU...)


## BALISES TITRES

    ON EN A 6 DISPONIBLES

    h1
    h2
    h3
    h4
    h5
    h6

## BALISES GENERALES

    div     => UNE LIGNE DANS LA PAGE
    span    => UN MORCEAU DE LIGNE

    <h1>titre1</h1>
    <div>ligne</div>
    <span>morceau de ligne</span>
    <span>2emorceau de ligne</span>
    <div>ligne2</div>


    ON PEUT INSERER DES BALISES A L'INTERIEUR D'AUTRES BALISES
    => BALISES IMBRIQUEES
    => ON VA TOUT LE TEMPS AVOIIR DES BALISES IMBRIQUEES

    <div>mon texte  <span style="color:red;">tres longue</span> pour apprendre le HTML</div>


    => UNE PAGE HTML EST COMPOSEE DE BALISES IMBRIQUEES

## UNE PAGE HTML5 CORRECTE

    <!DOCTYPE html>
    => ON VA CODER EN HTML VERSION 5 (HTML5)
    <html>
    </html>
    => ON A UNE BALISE html QUI ENGLOBE TOUT LE RESTE

    DANS LA BALISE html
    ON AURA 2 BALISE IMBRIQUEES head ET body
    => POUR AMELIORER LA LISIBILITE DU CODE HTML
    => ON INDENTE (DECALE DE 4 ESPACES VERS LA DROITE) 
        POUR MIEUX COMPRENDRE LES BALISES IMBRIQUEES

    <!DOCTYPE html>
    <html>
        <head>
        </head>
        <body>
        </body>
    </html>

    ...ET ON DOIT ENCORE RAJOUTER PLUS DE BALISES IMBRIQUEES
    ATTENTION: IL EXISTE DES BALISES QUI N'ONT PAS BESOIN D'ETRE FERMEES...
    <meta>
    => PAS DE BALISE FERMANTE </meta>

    ON PEUT AJOUTER DU CODE INACTIF
    => COMMENTAIRES
    <!-- COMMENTAIRE QUI SERA IGNORE PAR LE NAVIGATEUR -->

    <!--

    UN BLOC DE COMMENTAIRES
    SUR PLUSIEURS LIGNES

    -->

    <!DOCTYPE html>
    <html lang="en">
        <head>
            <!-- DONNE LE JEU DE CARACTERES (POUR LES ACCENTS ET CARACTERES SPECIAUX -->
            <meta charset="UTF-8">
            <!-- POUR L'AFFICHAGE SUR MOBILE ET TABLETTE (RESPONSIVE) -->
            <meta name="viewport" content="width=device-width, initial-scale=1.0">
            <!--POUR EDGE ET INTERNET EXPLORER -->
            <meta http-equiv="X-UA-Compatible" content="ie=edge">
            <!-- LE TEXTE AFFICHE DANS L'ONGLET DU NAVIGATEUR -->
            <title>Document</title>
        </head>
        <body>
            
        </body>
    </html>


## VOS PROCHAINES SEMAINES

    UTILISER WORDPRESS QUI VA CREER LE CODE HTML POUR MOI
    => UTILISATEUR QUI NE SAIT PAS OU NE VEUT PAS CODER
    => COOL ;-p

    CODER DES PAGES HTML A PARTIR DE ZERO
    => MOINS COOL :-/

    UTILISER DES BIBLIOTHEQUES OU DES FRAMEWORKS
    ET RAJOUTER NOTRE CODE EN PLUS DE CETTE BASE DE CODE
    => SCENARIO REEL 


## CET APRES MIDI

    JE RAJOUTE DE LA THEORIE ? non...

    EXERCICE PRATIQUE:

    CONTINUER A TRAVAILLER SUR VOTRE ARTICLE WORDPRESS POUR CREER VOTRE PAGE CV
    https://simplon.coderpro.fr/
    https://simplon.coderpro.fr/wp-admin/
    login:          studio
    mot de passe:   Guillaume:2020

    
    CODER UNE PAGE HTML DE ZERO...
    AVEC VISUAL STUDIO CODE
    CREER UN DOSSIER SUR LE BUREAU simplon
    DANS CE DOSSIER CREER UN SOUS-DOSSIER jour2
    ET DANS CE SOUS-DOSSIER CREER UNE PAGE HTML cv.html
    CODEE DE ZERO...
    OBJECTIF: CREER UNE PAGE POUR VOTRE CV

    POUR VALIDER VOTRE CODE HTML
    COPIER VOTRE CODE HTML ICI
    ET LANCER LA VERIFICATION DU CODE
    https://validator.w3.org/#validate_by_input


    CREER VOTRE SITE PERSO WORDPRESS
    https://yacine.coderpro.fr
    ...
    https://yacine.coderpro.fr/wp-admin/
    JE VAIS CREER UN COMPTE ADMINISTRATEUR
    LOGIN AVEC VOTRE PRENOM   yacine
    ET MOT DE PASSE:          (VOTRE NOM EN MAJUSCULES):2020
    IMPORTANT: CHANGER LE MOT DE PASSE ET EN CREER UN BIEN COMPLIQUE

    LE SITE PUBLIC
    https://isabelle.coderpro.fr/
    
    POUR ACCEDER A LA PARTIE ADMIN
    https://isabelle.coderpro.fr/wp-admin/
    LOGIN:          isabelle
    MOT DE PASSE:   NOMDEFAMILLE:2020



    LE SITE PUBLIC
    https://axel.coder.pro.fr/
    POUR ACCEDER A LA PARTIE ADMIN
    https://axel.coderpro.fr/wp-admin/
    LOGIN:          axel
    MOT DE PASSE:   NOMDEFAMILLE:2020


    LE SITE PUBLIC
    https://altas.coder.pro.fr/
    POUR ACCEDER A LA PARTIE ADMIN
    https://altas.coderpro.fr/wp-admin/


## LIENS HTML

    EN FRANCAIS

    https://developer.mozilla.org/fr/docs/Web/HTML/Element

    https://openclassrooms.com/fr/courses/1603881-apprenez-a-creer-votre-site-web-avec-html5-et-css3


    https://openclassrooms.com/fr/courses/1603881-apprenez-a-creer-votre-site-web-avec-html5-et-css3/1604361-creez-votre-premiere-page-web-en-html


    EN ANGLAIS

    https://www.freecodecamp.org/news/html-full-course-for-beginners/

    https://www.w3schools.com/html/



## DEMARRER AVEC WORDPRESS

    VERIFIER QUE SON SITE EST BIEN INSTALLE

    SE CONNECTER A LA PARTIE ADMINISTRATION

    (CONSEIL: GARDER LES 2 PAGES DANS LES FAVORIS...)

    ENSUITE DANS REGLAGES/LECTURE
    COCHER L'OPTION POUR NE PAS ATTIRER LES MOTEURS DE RECHERCHE
    (NE PAS OUBLIER D'ENREGISTRER...)

    CREER 2 PAGES
    Accueil
    Blog

    ET ENSUITE CHANGER LES OPTIONS
    DANS REGLAGES/LECTURE

    La page d’accueil affiche
        CHOISIR POUR PAGE D'ACCUEIL VOTRE PAGE Accueil
        CHOISIR POUR PAGE DES ARTICLES VOTRE PAGE Blog



    https://drive.google.com/drive/folders/
    
    0BxDBS7E
    aaokRZTV
    ockF0Si1
    VaUk

    ALLER SUR LE DOSSIER PARTAGE
    ET CHOISIR LE BLOC THEME-Divi.zip
    ET CHOISIR DE LE TELECHARGER










































