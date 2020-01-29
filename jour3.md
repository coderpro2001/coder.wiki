## JOUR 3

    LIVESHARE DU MERCREDI:

    https://prod.liveshare.vsengsaas.visualstudio.com/join?F4B13C6C9E472C81CFE7C0A0B22EA1D61398


    MISSIONS DU JOUR:

    * CREER UN COMPTE DISCORD

        https://discordapp.com/
        
    * AJOUTER AU SERVEUR

        https://discord.gg/h3bFD7


    * BONUS: TELECHARGER DISCORD



    * CREER UN COMPTE GITHUB

        https://github.com/


## RESUME DE L'EPISODE PRECEDENT

HTML
CSS
JS

PHP
SQL

WORDPRESS
=> OPEN SOURCE, GRATUIT 
ET C'EST CODE AVEC HTML, CSS, JS, PHP, SQL
=> COMPLEMENTAIRE AVEC L'APPRENTISSAGE DES LANGAGES

TOUT LE CODE HTML, CSS, JS, PHP, SQL
DONT VOUS AVEZ BESOIN POUR VOS PROJETS
EST SUREMENT DEJA QUELQUE PART SUR INTERNET

## EVALUATIONS PENDANT LA FORMATION

    * PROJET INDIVIDUEL: WORDPRESS
    * PROJET INDIVIDUEL: COTE DE ZERO
    * PROJET EQUIPE: SELON LE PROJET SUREMENT AVEC DES FRAMEWORKS 
                (EQUIPE DE 3 PERSONNES IDEALEMENT...)

    FRAMEWORKS: BIBLIOTHEQUES DE CODE (HTML, CSS, JS, PHP, SQL)
        OBLIGE A AJOUTER VOTRE CODE D'UNE CERTAINE MANIERE

        LARAVEL :   FRAMEWORK PHP+SQL
        WORDPRESS:  CMS = FRAMEWORK + PARTIE ADMIN (BACK-OFFICE...)
        BOOTSTRAP:  HTML+CSS+JS
        ...


## HTML ET CSS

    HTML EST UN LANGAGE DE BALISES 
    QUI MELANGE DU CONTENU 
    ET DU CODE HYPERTEXTE

    LE CODE HYPERTEXTE VA ETRE TRANSFORME PAR LE NAVIGATEUR
    EN UN AFFICHAGE GRAPHIQUE

    CHARTE GRAPHIQUE
    IDENTITE VISUELLE

    QUAND LE VISITEUR ARRIVE SUR UNE PAGE DU SITE
    IL DOIT AVOIR DES REPERES VISUELS QUI DONNE LA GARANTIE QU'IL EST SUR LE BON SITE
    ET QUAND LE VISITEUR VA NAVIGUER SUR LE SITE EN CHANGEANT DE PAGE
    IL DOIT GARDER LES MEMES REPERES VISUELS POUR COMPRENDRE QU'IL EST TOUJOURS SUR LE MEME SITE
    => header
        doit donner l'identité visuelle
            logo
            menu
            ...
            jeu de couleurs => palette graphique
            polices de caractères
        => CHARTE GRAPHIQUE EST L'ENSEMBLE DE CES ELEMENTS    
    => footer
            on va retrouver les mentions légales et le copyright, etc...



    UN SITE INTERNET EST UN ENSEMBLE DE PAGES
    ET POUR NOUS DEVELOPPEUR, UNE PAGE EST UN FICHIER .html
    ET POUR NAVIGUER SUR LE SITE, ON PROPOSE UN MENU AVEC DES LIENS QUI PERMETTENT DE CHANGER DE PAGE QUAND ON CLIQUE DESSUS


## BALISES PARENTES ET BALISES ENFANTS

    <header>
        <h1>CONTACTEZ-NOUS</h1>
        <nav>
            <a href="accueil.html">accueil</a>
            <a href="services.html">services</a>
            <a href="contact.html">contactez-nous</a>
        </nav>
    </header>


    header est une balise qui contient d'autres balises
    => ON APPELLE CELA UNE BALISE PARENT
    => ON VA AUSSI PARLER DE CONTAINER

    h1, nav SONT DES BALISES QUI SONT DANS UNE BALISE PARENTE
    => ON LES APPELLE DES BALISES ENFANTS
    => ON VA AUSSI PARLER DE CONTENU

    LA STRUCTURE D'UNE PAGE HTML FORME UNE ARBORESCENCE

## ATTRIBUTS DE BALISE


    DANS LES BALISES OUVRANTES, ON PEUT AJOUTER DES INFORMATION SUPPLEMENTAIRES AVEC LES ATTRIBUTS
    (PIEGE DU DEBUTANT: ON NE JAMAIS D'ATTRIBUTS SUR LES BALISES FERMANTES...)

    LES ATTRIBUTS SONT SOUS LA FORME
    nom="valeur"

    EXEMPLE:
    SI J'AI LE TEXTE accueil
    ET QUE JE VEUX LE TRANSFORMER EN LIEN
    JE LE METS DANS UNE BALISE a
    QUAND LE VISITEUR VA CLIQUER SUR LE LIEN
    IL FAUT DONNER L'INFORMATION DE LA PAGE VERS LAQUELLE ON VEUT ALLER
    => ON VA POUVOIR AJOUTER CETTE INFORMATION GRACE A UN ATTRIBUT href

    <a href="accueil.html">accueil</a>
    <a href="services.html">services</a>

    <header>
        <h1>CONTACTEZ-NOUS</h1>
        <nav>
            <a href="accueil.html">accueil</a>
            <a href="services.html">services</a>
            <a href="contact.html">contactez-nous</a>
        </nav>
    </header>


    VOTRE TRAVAIL DE DEVELOPPEUR WEB
    => APPRENDRE LES BALISES HTML
    ET LES ATTRIBUTS POUR CES BALISES
    (BON COURAGE...)

## ATTRIBUT style

    DANS LES BALISES ENFANTS DE LA BALISE body
    ON PEUT AJOUTER L'ATTRIBUT style A TOUTES LES BALISES

    L'ATTRIBUT style PERMET DE CONTROLER L'AFFICHAGE GRAPHIQUE

    color:rgb(0,0,0);           => NOIR
    color:rgb(255,255,255);     => BLANC
    color:rgb(255,0,0);         => ROUGE
    color:rgb(0,255,0);         => VERT
    color:rgb(0,0,255);         => BLEU

    AUTRE FACON D'ECRIRE LA MEME CHOSE
    (HEXADECIMAL...)

    color:#000000;           => NOIR
    color:#FFFFFF;          => BLANC
    color:#FF0000;         => ROUGE
    color:#00FF00;         => VERT
    color:#0000FF;         => BLEU

    ON COMPTE EN BASE 10
    0...9
    10...99
    100...999

    ON PEUT COMPTER 
    EN HEXADECIMAL      EN BASE 10
    0                   0
    1                   1
    2                   2
    3                   3
    4                   4
    5                   5
    6                   6
    7                   7
    8                   8
    9                   9
    A                   10
    B                   11    
    C                   12
    D                   13
    E                   14
    F                   15
    10                  16
    11                  17
    12                  18
    13                  19
    14                  20
    15                  21

    16x16               256
    FF



    DANS L'ATTRIBUT style 
    ON PEUT ECRIRE DU CODE CSS
    POUR CONTROLER L'AFFICHAGE DES ELEMENTS DE LA PAGE
    ON ECRIT SOUS LA FORME
    propriete1:valeur1;propriete2:valeur2;

    style=""        
        => CODE HTML ATTRIBUT D'UNE BALISE
    style="color:red;font-size:12px;"
        => VALEUR L'ATTRIBUT EST UNE LISTE DE PROPRIETES CSS


    LES PROPRIETES ONT GENERALEMENT DES NOMS LISIBLES
    => ASSEZ COOL POUR APPRENDRE LE CSS


    HTML => CREER LA STRUCTURE ET LE CONTENU DE LA PAGE
    CSS  => CREER LA MISE EN PAGE ET LE RENDU VISUEL

    ON VA SEPARER LE FOND DE LA FORME
    FOND    => CONTENU             => HTML
    FORME   => AFFICHAGE VISUEL   => CSS

## DRY => DON'T REPEAT YOURSELF

    EVITER DE DUPLIQUER DU CODE PARCE QUE SI ON DOIT CHANGER UNE VALEUR
    ON EST OBLIGE DE LE CHANGER DANS PLEIN D'ENDROITS DIFFERENTS
    (ON EST DES FLEMMARDS/PARESSEUX...)

    FLEX CSS POUR CREER DES COLONNES

    https://css-tricks.com/snippets/css/a-guide-to-flexbox/















