## LIVESHARE DU MERCREDI

https://prod.liveshare.vsengsaas.visualstudio.com/join?B6D324813793996000D86B0055C9B15E5F66


## RESUME DE L'EPISODE PRECEDENT

    CREATE      => CREER UN NOUVEL ARTICLE SUR LA PAGE admin.php
    READ        => AFFICHAGE DES ARTICLES SUR LA PAGE news.php
    UPDATE
    DELETE

    IMPORTANT DE COMMENCER PAR BIEN MODELISER LA BASE DE DONNEES
    => PARCE LE CODE A ECRIRE VA S'APPUYER SUR CETTE MODELISATION

## FORMULAIRES

    DONNER UN FORMULAIRE CHACUN A VOTRE TOUR

    FORMULAIRE DE CONTACT           => CREATE
    FORMULAIRE D'INSCRIPTION        => CREATE
    FORMULAIRE DE RECHERCHE         => READ
    FORMULAIRE DE COMMENTAIRES      => CREATE
    FORMULAIRE DE MODIFICATION DE CONTENU => UPDATE
    FORMULAIRE DE PRISE DE RENDEZ VOUS      => CREATE
    FORMULAIRE DE PAIEMENT                  => UPDATE+CREATE
    FORMULAIRE DE RENOUVELLEMENT D'ABONNEMENT   => UPDATE
    FORMULAIRE DE CREATION DE PRODUIT           => CREATE
    FORMULAIRE D'ACTIVATION DE COMPTE           => UPDATE
    FORMULAIRE DE LOGIN                         => READ
    FORMULAIRE DE LOGOUT / DECONNEXION          => READ
    FORMULAIRE DE MOT DE PASSE OUBLIE           => UPDATE
    FORMULAIRE DE PUBLICATION D'ARTICLE         => CREATE
    FORMULAIRE DE SUPPRESSION DE COMPTE         => DELETE
    FORMULAIRE DE RECUPERATION DE SES DONNEES   => READ
    FORMULAIRE DES SOUSCRIPTION DE CONTRAT      => CREATE
    FORMULAIRE DE QUESTIONS/REPONSES (QCM)      => READ+CREATE/UPDATE
    FORMULAIRE DE SONDAGE (QUESTIONS/REPONSES/QCM)  => READ+CREATE/UPADET
    FORMULAIRE DE MISE A JOUR DE COMPTE (POLE EMPLOI...) => UPDATE
    FORMULAIRE ADMINISTRATIF DE DEMANDE DE DOCUMENTS    => READ+CREATE
    FORMULAIRE D'INVITATION (VOS MESSAGES/EMAILS/...)   => CREATE
    FORMULAIRE DE CONNEXION/RESEAU SOCIAL               => UPDATE/CREATE
    FORMULAIRE DE PRISE DE COMMANDE                     => CREATE
    ...

    EXEMPLE DE MARK ZUCKERBERG:
    FACEBOOK EST UN SITE DE FORMULAIRE...

    BUSINESSS MODEL DES MARKETPLACE
    => ON CREE UNE PLATEFORME DE PUBLICATION DE CONTENUS (CRUD)
    => ET LES VISITEURS VONT CREER LE CONTENU AVEC DES FORMULAIRES
    FACEBOOK
    GMAIL
    TWITTER
    LEBONCOIN
    AMAZON
    LINKEDIN
    ...


## SECURITE: ATTAQUE PAR INJECTION SQL

    CHEVAL DE TROIE
    => CADEAU EMPOISONNE

    POUR CONSTRUIRE NOTRE REQUETE SQL
    ON CONCATENE DES TEXTES QUI VIENNENT DE L'EXTERIEUR

    * SCENARIO NORMAL:

    CODE1 EXTERIEUR CODE2

    * SCENARIO HACKE: ON AJOUTE UN ELEMENT DANGEREUX NON PREVU

    CODE1 EXTERIEUR CODE2 DANGER CODE1 EXTERIEUR CODE2


## SCENARIO NORMAL

    LE DEVELOPPEUR A PREVU DE CONSTRUIRE UNE SEULE REQUETE

```sql

    INSERT INTO articles ( titre, contenu, image, datePublication, categorie) VALUES ( 'titre', 'contenu', 'assets/img/photo1.jpg', '2020-03-04 11:51:58', 'categorie')

```

## SCENARIO HACKER

    ... MAIS LE HACKER DETOURNE LE CODE EN 3 REQUETES
    ... (ET INJECTE UNE REQUETE DANGEREUSE AU MILIEU)

```sql

    INSERT INTO articles ( titre, contenu, image, datePublication, categorie) VALUES ( 'titre', 'contenu', 'assets/img/photo1.jpg', '2020-03-04 11:51:58', 'categorie');

    DELETE FROM articles;

    INSERT INTO articles ( titre, contenu, image, datePublication, categorie) VALUES ( 'titre', 'contenu', 'assets/img/photo1.jpg', '2020-03-04 11:51:58', 'categorie');

```

## REQUETES PREPAREES SQL

EXEMPLE AVEC UN SCENARIO CREATE

```php

    $tabAssoColonneValeur = [
        "titre"            => $_REQUEST["titre"],
        "contenu"          => $_REQUEST["contenu"],
        "image"            => $_REQUEST["image"],
        "datePublication"  => $_REQUEST["datePublication"],
        "categorie"        => $_REQUEST["categorie"],
    ];

    // ETAPE2: ON VA CONSTRUIRE LA REQUETE SQL INSERT
    // POUR SE PROTEGER, ON NE VA PAS CONCATENER AVEC DES ELEMENTS EXTERIEURS
    $requeteSQL   =
<<<CODESQL

INSERT INTO articles
( titre, contenu, image, datePublication, categorie)
VALUES
( :titre, :contenu, :image, :datePublication, :categorie) 

CODESQL;

```

```php
<?php
// ETAPE1: CONNECTER PHP A SQL
$pdo = new PDO("mysql:host=localhost;dbname=blog;charset=utf8;", "root", "");

// ETAPE2a: ON ENVOIE LA REQUETE PREPAREE
// PDOStatement EST UN CONTAINER QUI ENGLOBE LES RESULTATS DE LA REQUETE SQL
$pdoStatement = $pdo->prepare($requeteSQL);

// ETAPE2b: ON FOURNIT LES DONNEES EXTERIEURES A PART
$pdoStatement->execute($tabAssoColonneValeur);

```


## EXERCICE POUR CET APRES-MIDI


    SUR LE SITE blog
    AJOUTER LE CREATE ET VERIFIER QUE LE READ FONCTIONNE TOUJOURS
    * METTRE A JOUR LE CODE AVEC prepare ET execute
        POUR SE PROTEGER CONTRE LES INJECTIONS SQL


    BONUS:
    ESSAYER DE CODER LE SCENARIO 

    * DELETE 

    * ET UPDATE   (LE PLUS COMPLIQUE...)

        EXEMPLE:
        UPDATE `articles` 
        SET `titre` = 'modif' 
        WHERE 
        `articles`.`id` = 11;



## INSTALLATION LAMP LINUX

    POUR INSTALLER UN SERVEUR WEB SUR SON ORDINATEUR

    https://openclassrooms.com/fr/courses/918836-concevez-votre-site-web-avec-php-et-mysql/4237816-preparez-votre-environnement-de-travail#/id/r-4443743


## EXTRACT POUR CREER DES VARIABLES


```
<?php

foreach($tabLigne as $tabAsso)
{
    /*
    $id         = $tabAsso["id"];
    $titre      = $tabAsso["titre"];
    $contenu    = $tabAsso["contenu"];
    $image      = $tabAsso["image"];
    $categorie  = $tabAsso["categorie"];
    */
    // SIMPLIFICATION
    // https://www.php.net/manual/fr/function.extract.php
    // extract CREE DES VARIABLES A PARTIR DES CLES DU TABLEAU ASSOCIATIF
    extract($tabAsso); 

    echo
<<<CODEHTML

    <article class="$categorie">
        <img src="$image" alt="photo1">
        <h3>$titre</h3>
        <p>$contenu</p>
    </article>

CODEHTML;
}

```


## PB SQL EN DOUBLE


    sudo systemctl disable mysql


    A LA MAIN, DANS LE TERMINAL

    sudo service mysql stop
    (donner le mot de passe utilisateur linux)

    sudo /opt/lampp/manager-linux-x64.run
    (...OUVRIR LA FENETRE DE XAMPP... 
    ...ET ALLER SUR L'ONGLET "Manage Servers"
    ..ET FAIRE start SUR LE SERVEUR MySQL...)




















