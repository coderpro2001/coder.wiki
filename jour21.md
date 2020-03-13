## LIEN LIVESHARE MERCREDI

    https://prod.liveshare.vsengsaas.visualstudio.com/join?A8551B37DABC6A1F57AC79E9ABBC1D4BB2BA



## RESUME DE L'EPISODE PRECEDENT

    CRUD
    Create
    Read

    Update
    Delete

    DANS UN PROJET blog

    HTML, CSS, JS, PHP, SQL
    => CODER DE ZERO
    => EN FORMATION, C'EST UTILE COMPRENDRE LES MECANISMES EN DETAILS
    => TRES LONG DE TOUT DEVELOPPER DE ZERO

    => EN REALITE, ON TRAVAILLE AVEC DES FRAMEWORKS OU DES CMS
    => CES PROCHAINS JOURS, ON VA AUSSI REVENIR VERS WORDPRESS
    => Content Management System (CMS)
    => Système de Gestion de Contenu


    PLUS ON AVANCE DANS PHP, PLUS ON AURA DES PROBLEMATIQUES
    => CHEVAL DE TROIE
    => INJECTION SQL

    ONCLE BEN DISAIT:
    DE GRANDS POUVOIRS AMENENT DE GRANDES RESPONSABILITES...
    (ET SURTOUT DE GROS PROBLEMES...)

## TECHNIQUES DE PROGRAMMATION

    EN ENTREPRISE, LE NIVEAU DEMANDE EST LA PROGRAMMATION ORIENTE OBJET (POO)

    TOUT EST OBJET (EN JAVASCRIPT...)
    OBJET ET TABLEAUX SONT SIMILAIRES
    => HISTORIQUEMENT, UN OBJET EST UNE EVOLUTION DES TABLEAUX...
    => PERMET DE STOCKER PLUSIEURS VALEURS

    UN DEV DEVRAIT ECRIRE AUTOUR DE 400/500 LIGNES DE CODE PAR JOUR
    => PAR SEMAINE => 2.000 LIGNES DE CODE
    => X50 SEMAINES => 100.000 LIGNES DE CODE / AN

    C'EST UNE PROBLEMATIQUE DE POUVOIR GERER DES CENTAINES DE MILLIERS DE LIGNE DE CODE...

    => LES DEVELOPPEURS DOIVENT RANGER LEUR CODE
    => POUR LE MOMENT, ON DECOUPE NOTRE CODE DANS DES FICHIERS

    => LA TECHNIQUE DE PROGRAMMATION FONCTIONNELLE

    => RANGER SON CODE DANS DES FONCTIONS
    => CREER DES FONCTIONS POUR RANGER SON CODE

    EN JS

    function faireTravail ()
    {

    }

    EN PHP

    function faireTravail ()
    {

    }

    https://informationisbeautiful.net/visualizations/million-lines-of-code/

    LA PROGRAMMATION FONCTIONNELLE PERMET DE RANGER SON CODE DANS DES FONCTIONS
    => BIEN POUR DES PROJETS AUTOUR DE 10.000/100.000 DE CODE
    => PAS ASSEZ SUFFISANT ACTUELLEMENT

    POUR GERER DES PLUS GROS VOLUMES DE CODE
    => PROGRAMMATION ORIENTE OBJET
    => PERMET DE GERER DES VOLUMES DE CODE DE +1.000.000 LIGNES
    => DEPUIS LES ANNEES 1990 STANDARD DE PROGRAMMATION

    LA BONNE NOUVELLE: C'EST SUFFISANT ACTUELLEMENT

    => OBJECTIF DE LA FORMATION
    => VOUS APPRENDRE A DEVELOPPER EN ORIENTE-OBJET


## LES FONCTIONS

    DANS UN LANGAGE DE PROGRAMMATION, ON A DEJA A NOTRE DISPOSITION
    DES FONCTIONS

    EN PHP, IL Y A DES MILLIERS DE FONCTIONS DISPONIBLES
    => LE COTE COOL DE PHP
    => fetch (PLUTOT UNE METHODE...UNE METHODE EST COMME UNE FONCTION EN POO)
    => echo, require SONT DES PRIMITIVES, MAIS ON PEUT LES UTILISER COMME DES FONCTIONS...


    count
    https://www.php.net/manual/fr/function.count.php

    file_put_contents
    https://www.php.net/manual/fr/function.file-put-contents.php

    mail
    https://www.php.net/manual/fr/function.mail.php

    EN TANT QUE DEV, ON VA AUSSI POUVOIR CREER NOS FONCTIONS

    function faireTravail ($entree1, $entree2)
    {
        echo "texte à afficher"; 
        // AFFICHAGE => SORTIE POUR LE PROGRAMME
        
        // DANS LA FONCTION faireTravail
        // ON PRODUIT UNE SORTIE $valeurSortie
        return $valeurSortie;
    }

    function faireTache2 ()
    {

        // DANS LA FONCTION faireTache2
        // ON PRODUIT UNE SORTIE $valeurSortie2
        return $valeurSortie2;
    }

    EN PROGRAMMATION FONCTIONNELLE, ON DEVRAIT RANGER TOUT SON CODE
    DANS DES FONCTIONS

    EN PROGRAMMATION ORIENTE OBJET, ON DEVRA RANGER SON CODE DANS DES METHODES 
    => UNE METHODE EST UNE FONCTION RANGEE DANS UNE CLASSE


    EXEMPLES:
    // ETAPE1
    // DEFINITION OU DECLATION DE LA FONCTION
    // IMPORTANT => CODE EN ATTENTE
    function additionner ($entier1, $entier2)
    {
        // $resultat EST UNE VARIABLE LOCALE A LA FONCTION
        // LA VARIABLE LOCALE N'EXISTE QUE DANS LA FONCTION
        $resultat = $entier1 + $entier2;
        return $resultat;        
    }

    // ETAPE2
    // APPEL DE LA FONCTION
    // => MOMENT OU ON ACTIVE LE CODE DE LA FONCTION
    // C'EST AU MOMENT OU ON APPELLE LA FONCTION 
    // QU'ON FOURNIT LES VALEURS AUX PARAMETRES
    $somme = additionner(3, 5); 
    // => CA FAIT COMME SI ON AVAIT ECRIT $entier1 = 3 ET $entier2 = 5


    EXEMPLE: FONCTION QUI RENVOIE LE PLUS PETIT DE 2 NOMBRES

    // ETAPE1: DECLARATION
    function comparer ($nombre1, $nombre2)
    {
        if ($nombre1 < $nombre2)
        {
            $resultat = $nombre1;
        }
        else
        {
            $resultat = $nombre2;
        }
        // IL FAUT RENVOYER LE PLUS PETIT DES 2 NOMBRES
        return $resultat;
    }

    // ETAPE1: DECLARATION
    function comparerBis ($nombre1, $nombre2)
    {
        $resultat = $nombre2;
        if ($nombre1 < $nombre2)
        {
            $resultat = $nombre1;
        }
        // IL FAUT RENVOYER LE PLUS PETIT DES 2 NOMBRES
        return $resultat;
    }

    // ETAPE1: DECLARATION
    function comparerTer ($nombre1, $nombre2)
    {
        if ($nombre1 < $nombre2)
        {
            return $nombre1;
        }
        else
        {
            return $nombre2;
        }
    }

    // EXEMPLE3:
    // CREER UNE FONCTION QUI RENVOIE LE PLUS PETIT ENTRE 3 NOMBRES

    function comparer3Nb ($nombre1, $nombre2, $nombre3)
    {
        // QUEL SERAIT LE CODE ?
        if ( ($nombre1 < $nombre2) && ($nombre1 < $nombre3))
        {
            $resultat = $nombre1;
        }
        else if ( ($nombre2 < $nombre1)  && ($nombre2 < $nombre3) )
        {
            $resultat = $nombre2;
        }    
        else
        {
            $resultat = $nombre3;
        }
    }


    // EXEMPLE 4
    // CREER UNE FONCTION QUI RENVOIE LE PLUS PETIT NOMBRE DANS UN TABLEAU

    // ETAPE1: DECLARATION DE LA FONCTION
    function renvoyerMin ($tabNombre)
    {
        // QUEL SERAIT LE CODE POUR OBTENIR CE RESULTAT ?
        // SI JE VEUX PRENDRE CHAQUE ELEMENT D'UN TABLEAU
        // => BOUCLE
        // IL FAUT DONNER UNE VALEUR A $plusPetit
        $plusPetit = $tabNombre[0]; // ON PREND LA PREMIERE VALEUR
        foreach($tabNombre as $nombre)
        {
            // SI JE COMPARE DES VALEURS => CONDITION
            if ($nombre < $plusPetit)
            {
                // $nombre EST PLUS PLUS PETIT QUE $plusPetit
                // DONC $nombre DEVIENT LE PLUS PETIT
                $plusPetit = $nombre;
            }
        } 

        return $plusPetit;
    }

    // ETAPE2: APPELER LA FONCTION AVEC DES VALEURS
    // CONSEIL: COMMENT VOUS FAITES AVEC VOTRE CERVEAU HUMAIN ?
    $min = renvoyerMin([ 20, 6, 50, 8, 47, 0 ]);
    // ON LIT DE GAUCHE A DROITE
    // ET ON COMPARE LE PLUS PETIT AVEC LE NOUVEAU NOMBRE
    // => ALGORITHMIQUE
    // => ENSEMBLE DES ETAPES POUR RESOUDRE UN PROBLEME
    // =>TRAVAIL DU DEVELOPPEUR: TRADUIRE CES ETAPES EN CODE


## BATTLEDEV POUR S'ENTRAINER A L'ALGORITHMIQUE

    https://www.isograd.com/FR/solutionconcours.php


## EXERCICE DE CREATION DE FONCTIONS

    // CREER UNE FONCTION POUR CALCULER LE PRIC TTC
    // EN PARAMETRE, ON DONNE LE PRIXHT ET LE TAUX DE TVA

    // ETAPE1: DECLARER LA FONCTION
    function calculerPrixTTC ($prixHT, $tva)
    {
        $prixTTC = $prixHT * 1 + $prixHT * ( $tva / 100 );

        // factorisation
        // $prixTTC = $prixHT * (1 + $tva / 100);

        return $prixTTC;
    }


    // ETAPE2: APPEL DE LA FONCTION
    $prixTTC = calculerPrixTTC(100, 20);    
    // RESULTAT ATTENDU = 120




    // CREER UNE FONCTION 
    // QUI CALCULE LA SURFACE DES 4 MURS D'UNE PIECE
    // EN PARAMETRE, ON DONNERA LA LONGUEUR, LA LARGEUR ET LA HAUTEUR
    function calculerSurface ($longueur, $largeur, $hauteur)
    {
        $surfaceMurs = $longueur * $hauteur * 2 + $largeur * hauteur * 2;
        // facorisation
        $surfaceMurs = 2 * $hauteur * ($longueur + $largeur);

        return $surfaceMurs;
    }


    // ETAPE 2
    $surfaceMurs = calculserSurface(5, 4, 3);
    // => RESULTAT = 120

    // CREER UNE FONCTION LE VOLUME D'UNE PIECE


## EXERCICES: CREER DES FONCTIONS

    ENONCE: CREER UN FICHIER PAR FONCTION

    ET DANS CHAQUE FICHIER DEFINIR LA FONCTION DEMANDEE
    ET ENSUITE APPELER LA FONCTION 2 FOIS AVEC DES PARAMETRES DIFFERENTS
    POUR VERIFIER QU'ON OBTIENT LES BONS RESULTATS

    BONUS: ECRIRE LES MEMES FONCTIONS EN JS

    ASTUCE: VOUS DEMANDER COMMENT VOTRE CERVEAU HUMAIN PROCEDE... ;-p

### EXO1

    * exo1: CREER UNE FONCTION QUI RENVOIE LE PLUS PETIT ENTRE 2 NOMBRES

        CREER LE FICHIER exo1.php
        ET DANS CE FICHIER AJOUTER LE CODE
        ETAPE1: DECLARATION DE LA FONCTION
        ETAPE2: APPELER LA FONCTION 2 FOIS AVEC DES VALEURS DIFFERENTES POUR LES PARAMETRES

### EXO2

    * exo2: CREER UNE FONCTION QUI RENVOIE LE PLUS PETIT 
        ENTRE 3 NOMBRES RECUS EN PARAMETRES

        NOTE: VOUS POUVEZ AVOIR BESOIN DES OPERATEURS LOGIQUES: 
            ET:      &&      AND 
            OU:      ||      OR
        
        https://www.php.net/manual/fr/language.operators.logical.php

        // LA MEILLEURE FACON: UTILISER LA FONCTION min DE PHP
        // https://www.php.net/manual/fr/function.min.php

### EXO3

    * exo3: CREER UNE FONCTION QUI RENVOIE LE PLUS PETIT NOMBRE 
                DANS UN TABLEAU (FOURNI EN PARAMETRE)

### EXO4

    * exo4: CREER UNE FONCTION QUI RENVOIE LE PRIX TTC 
        A PARTIR DU PRIX HT ET DU TAUX TVA

### EXO5

    * exo5: CREER UNE FONCTION QUI RENVOIE LA SURFACE DES 4 MURS 
        SI ON DONNE EN PARAMETRES: HAUTEUR, LARGEUR ET LONGUEUR

### EXO6

    * exo6: CREER UNE FONCTION QUI RENVOIE LA SOMME DES NOMBRES 
        DANS UN TABLEAU EN PARAMETRE

### EXO7

    * exo7: CREER UNE FONCTION QUI COMPTE LE NOMBRE DE VALEURS PAIRS 
        DANS UN TABLEAU RECU EN PARAMETRE

    $resultat = compterPair([ 1, 2, 17, 25]);
    // $resultat = 1
    // PAIR     => 2
    // IMPAIR   => 1, 17, 25

    // PAIR OU IMPAIR => DIVISIBLE PAR 2 OU PAS
    // ASTUCE   => MODULO % => RESTE DE LA DIVISION
    // PAIR     => RESTE DE LA DIVISION PAR 2 EST 0
    // IMPAIR   => RESTE DE LA DIVISION PAR 2 EST 1

    // RESTE DE LA DIVISION
    // 7 MODULO 2 = 1
    // 6 MODULO 2 = 0


    $tabNombre = [ 18, 4, 7, 0, 24, 22, 47, 199 ];
    // CERVEAU HUMAIN => RESULTAT = 5

    // MON CERVEAU PREND LES NOMBRES DU PREMIER AU DERNIER
    // ET POUR CHAQUE NOMBRE, MON CERVEAU SE DEMANDE SI CE NOMBRE EST PAIR OU IMPAIR
    // SI LE NOMBRE EST PAIR ALORS ON AUGMENTE LE COMPTEUR DE 1

    // ENSUITE, IL FAUT TRADUIRE CES ETAPES EN CODE
    function compterPair($tabNombre)
    {
        // VALEUR INITIALE AU COMPTEUR
        $compteur = 0;
        // IL FAUT CODER LE FONCTIONNEMENT DU CERVEAU
        // MON CERVEAU PREND LES NOMBRES DU PREMIER AU DERNIER
        // EN PROGRAMMATION => BOUCLE
        foreach($tabNombre as $nombre)
        {
            // ET POUR CHAQUE NOMBRE, 
            // MON CERVEAU SE DEMANDE SI CE NOMBRE EST PAIR OU IMPAIR
            // EN PROGRAMMATION => CONDITION if...else...
            if (($nombre % 2) == 0) 
            {
                // PAIR
                // SI LE NOMBRE EST PAIR ALORS ON AUGMENTE LE COMPTEUR DE 1
                // EN PROGRAMMATION => VARIABLE POUR MEMORISER UNE VALEUR NOMBRE
                // $compteur++;
                $compteur = $compteur + 1;
            }
            else
            {
                // IMPAIR
                // OPTIONNEL
            }
        }

        return $compteur;
    }

### EXO8

    * exo8: CREER UNE FONCTION concatenerTexte 
        QUI CONCATENE LES LETTRES DANS UN TABLEAU (EN PARAMETRE)
        ET QUI AJOUTE UNE VIRGULE ENTRE LES LETTRES
        (ATTENTION: PAS DE VIRGULE AU DEBUT, NI A LA FIN)

        concatenerTexte([ 'a', 'b', 'c', 'd' ]);
        // RESULTAT UN TEXTE "a,b,c,d"

        concatenerTexte([ 'i', 'j', 'k' ]);
        // RESULTAT UN TEXTE "i,j,k"


```php
<?php

    // EXO 8

    // ETAPE1: DECLARATION
    // ATTENTION: LA FONCTION NE PREND QU'UN SEUL PARAMETRE
    // QUI EST UN TABLEAU AVEC PLUSIEURS VALEURS
    function concatenerTexte ($tablettre)
    {
        // ICI IL FAUT AJOUTER LE CODE MANQUANT...
        
        // IL FAUT PARCOURIR LE TABLEAU
        // ET POUR CHAQUE VALEUR DU TABLEAU
        // IL FAUT LE CONCATENER
        // EN SEPARANT LES VALEURS PAR UNE VIRGULE

        // ON DONNE UNE VALEUR INITIALE
        $resultat = "";

        // IL FAUT PARCOURIR LE TABLEAU
        // => UNE BOUCLE
        foreach($tablettre as $indice => $lettre)
        {
            // ET POUR CHAQUE VALEUR DU TABLEAU
            // IL FAUT LE CONCATENER
            // EN SEPARANT LES VALEURS PAR UNE VIRGULE
            // SOIT ON RAJOUTE LA VIRGULE
            // SOIT ON NE RAJOUTE PAS LA VIRGULE
            // => CONDITION
            if ($indice > 0)
            {
                // JE RAJOUTE LA VIRGULE
                $resultat = "$resultat," . "$lettre";
            }
            else
            {
                // ON EST SUR LE PREMIER ($indice == 0)
                $resultat = "$resultat" . "$lettre";
            }
        }

        return $resultat;
    }    

    // APPEL2: APPEL DE LA FONCTION
    $texteConcatene = concatenerTexte([ 'a', 'b', 'c', 'd' ]);
    // TABLEAU ORDONNE
    // INDICE 0 => VALEUR 'a'
    // INDICE 1 => VALEUR 'b'

    echo "<h1>LE RESULTAT EST $texteConcatene</h1>";

    function concatenerTexteBis ($tablettre)
    {
        // VALEUR INITIALE: LE PREMIER ELEMENT DU TABLEAU
        $resultat = $tablettre[0];
        // QUAND ON PARCOURT LE TABLEAU
        // ALORS IL FAUT COMMENCER AU 2E ELEMENT
        // (indice = 1)
        for($i=1; $i <count($tablettre); $i++)
        {
            $lettre = $tablettre[$i];
            // ON CONCATENE AVEC LA VIRGULE
            $resultat  = "$resultat,$lettre";
        }
        return $resultat;
    }

    $texteConcatene = concatenerTexteBis([ 'a', 'b', 'c', 'd' ]);
    // TABLEAU ORDONNE
    // INDICE 0 => VALEUR 'a'
    // INDICE 1 => VALEUR 'b'

    echo "<h1>LE RESULTAT BIS EST $texteConcatene</h1>";

```


### EXO9

    * exo9: CREER UNE FONCTION calculerPrixTotal 
        QUI PREND EN PARAMETRES 2 TABLEAUX
        $tabQuantite
        $tabPrixUnitaire
        ET QUI RENVOIE LE PRIX TOTAL DU PANIER

        NOTE: L'ORDRE DES VALEURS DANS LES 2 TABLEAUX EST CORRECTEMENT FOURNI

    EXEMPLE:
    $tabQuantite     = [ 1,  2,  3,  4 ];
    $tabPrixUnitaire = [ 10, 20, 30, 40 ];
    $prixTotal       = calculerPrixTotal($tabQuantite, $tabPrixUnitaire);    
    // $prixTotal => 300 EUROS 


```php
<?php

// CREER UNE FONCTION POUR CALCULER LE PRIX TOTAL
// LES 2 TABLEAUX ONT LE MEME NOMBRE D'ELEMENTS
function calculerPrixTotal ($tabQuantite, $tabPrixUnitaire)
{
    // ICI IL FAUT AJOUTER LE CODE MANQUANT
    // PRIXTOTAL = 1x10 + 2x20 + 3x30 + 4x40
    // J'AI PARCOURU LES 2 TABLEAUX
    // POUR PRENDRE CHAQUE ELEMENT
    // ET JE MULTIPLIE LES VALEURS => SOUS-TOTAL
    // ET JE RAJOUTE LE SOUS-TOTAL AU TOTAL
    
    // VALEUR INITIALE
    $total = 0;

    // J'AI PARCOURU LES 2 TABLEAUX
    // BOUCLE => for
    for ($indice=0; $indice < count($tabPrixUnitaire); $indice++)
    {
        // POUR PRENDRE CHAQUE ELEMENT
        // ET JE MULTIPLIE LES VALEURS => SOUS-TOTAL
        $prixUnitaire = $tabPrixUnitaire[$indice];
        $quantite     = $tabQuantite[$indice];
        // LA BOUCLE PERMET DE REUNIR LES 2 INFOS DES 2 TABLEAUX
        // POUR EFFECTUER LA MULTIPLICATION
        $sousTotal    = $prixUnitaire * $quantite;

        // ET JE RAJOUTE LE SOUS-TOTAL AU TOTAL
        $total = $total + $sousTotal;    
    }

    return $total;
}


$tabQuantite     = [ 1,  2,  3,  4 ];
$tabPrixUnitaire = [ 10, 20, 30, 40 ];
$prixTotal       = calculerPrixTotal($tabQuantite, $tabPrixUnitaire);    
// $prixTotal => 300 EUROS 

echo "<h1>PRIX TOTAL PANIER: $prixTotal euros</h1>";

```

### EXO10

    * exo10: CREER UNE FONCTION creerDeleteSQL  
        LA FONCTION PREND 2 PARAMETRES: $nomTable ET $id
        ET RENVOIE LE CODE SQL POUR UN DELETE
        
        ET SI ON APPELLE LA FONCTION
        creerDeleteSQL("contact", 5);

        DEVRA RENVOYER LE TEXTE CONCATENE SUIVANT:

        DELETE FROM contact
        WHERE id = 5

```php
<?php

// ETAPE1
// CE CODE SERA DANS UN FICHIER A PART QUI SERA CHARGE AU DEBUT
function creerDeleteSQL ($nomTable, $id)
{
    // IL FAUT CONCATENER LES PARAMETRES POUR OBTENIR LE CODE SQL
    $resultat = 
<<<CODESQL

DELETE FROM $nomTable
WHERE id = $id

CODESQL;

    // LA FONCTION DOIT RENVOYER UN TEXTE QUI EST DU CODE SQL
    return $resultat;
}


// ETAPE2:
$codeSQL = creerDeleteSQL("contact", 5);
echo "<h1>LE CODE SQL EST: $codeSQL</h1>";


```

### EXO11

    * exo11: CREER UNE FONCTION creerInsertSQL 
        LA FONCTION PREND 2 PARAMETRES
        LE NOM DE LA TABLE SQL:     $nomTable
        UN TABLEAU ASSOCIATIF:      $tabAssoColVal

        ET SI ON APPELLE LA FONCTION

        $requeteSQLPreparee = creerInsertSQL(
                                    "newsletter", 
                                    [ "nom" => "julie", "email" => "julie@nomail.me" ]);

        echo "<pre>$requeteSQLPreparee</pre>";

        /*
            ON DEVRAIT OBTENIR LE TEXTE CONCATENE

            INSERT INTO newsletter
            ( nom, email )
            VALUES
            ( :nom, :email )

        */

        // ATTENTION: 
        // LES VALEURS DU TABLEAU ASSOCIATIF NE SONT PAS UTILISEES
        // ON MET DES JETONS (TOKENS) A LA PLACE DES VALEURS
        // SEULS LES CLES DU TABLEAU ASSOCIATIF SERVENT...


```
<?php


function creerInsertSQL ($nomTable, $tabAssoColVal)
{
    // ON DOIT CONCATENER LES INFORMATIONS RECUES EN PARAMETRE
    // POUR OBTENIR LE CODE SQL ATTENDU

    // VALEURS INITIALES
    $liste1 = "";
    $liste2 = "";

    // JE VEUX EXTRAIRE LES CLES DU TABLEAU ASSOCIATIF
    // => BOUCLE
    // ATTENTION: JE SUIS OBLIGE DE CREER LA VARIABLE $valeur 
    // MEME SI ELLE NE SERT PAS

    // ASTUCE: SI J'AI BESOIN DE L'INDICE ALORS JE LE RAJOUTE EN PLUS 
    $indice = 0;
    foreach($tabAssoColVal as $cle => $valeur)
    {
        // echo "(DEBUG:$cle/$valeur)";

        // ASTUCE: ON UTILISE $indice POUR SAVOIR SI ON EST SUR LE PREMIER ELEMENT
        if ($indice == 0)
        {
            // PREMIER ELEMENT: PAS DE VIRGULE
            $liste1 = $liste1 . $cle;
            $liste2 = $liste2 . ":". $cle;
        }
        else
        {
            // LES ELEMENTS APRES: AVEC VIRGULE
            $liste1 = $liste1 . ", " . $cle;
            $liste2 = $liste2 . ", :". $cle;

        }

        // IL NE FAUT PAS OUBLIER DE L'INCREMENTER
        $indice++;
    }

    $resultat = 
<<<CODESQL

INSERT INTO $nomTable
( $liste1 )
VALUES
( $liste2 )

CODESQL;


    // ON DOIT RENVOYER UN TEXTE QUI EST UN CODE SQL
    return $resultat;
}

$requeteSQLPreparee = creerInsertSQL(
    "newsletter", 
    [ "nom" => "julie", "email" => "julie@nomail.me" ]);

echo "<pre>$requeteSQLPreparee</pre>";

/*
ON DEVRAIT OBTENIR LE TEXTE CONCATENE

INSERT INTO newsletter
( nom, email )
VALUES
( :nom, :email )

*/

```

### EXO12

    * exo12: CREER UNE FONCTION creerUpdateSQL 
        LA FONCTION PREND 3 PARAMETRES
        LE NOM DE LA TABLE SQL:     $nomTable
        UN TABLEAU ASSOCIATIF:      $tabAssoColVal

        EXEMPLE D'UTILISATION:

        $requeteSQLPreparee = creerUpdateSQL(
                                "newsletter", 
                                [ "nom" => "julie", "email" => "julie@nomail.me" ]);

        echo "<pre>$requeteSQLPreparee</pre>";

        /*
        ON DEVRAIT OBTENIR LE TEXTE CONCATENE

        UPDATE newsletter
        SET
        nom = :nom,
        email = :email
        WHERE 
        id = :id

        */
        // ATTENTION: 
        // LES VALEURS DU TABLEAU ASSOCIATIF NE SONT PAS UTILISEES
        // ON MET DES JETONS (TOKENS) A LA PLACE DES VALEURS
        // SEULS LES CLES DU TABLEAU ASSOCIATIF SERVENT...

### EXO13

    * exo13: DESSINER UN DAMIER dessinerDamier
        EN PARAMETRE, ON DONNE LE NOMBRE DE CASES PAR COTE

        NOTE: ON POURRA UTILISER 
                "\n" POUR LE RETOUR A LA LIGNE 
                OU BIEN "<br>" EN HTML

        SI ON APPELLE LA FONCTION

        dessinerDamier(3);

        ON DEVRAIT OBTENIR LE TEXTE SUIVANT

        X0X
        0X0
        X0X

        SI ON APPELLE LA FONCTION

        dessinerDamier(4);

        ON DEVRAIT OBTENIR LE TEXTE SUIVANT

        X0X0
        0X0X
        X0X0
        0X0X

### EXO14

    * exo14: CREER UNE FONCTION distribuerBillet 
        QUI DISTRIBUE LES BILLETS
        EN PARAMETRE, ON FOURNIT LE MONTANT DEMANDE

        // ON PRENDRA COMME BILLETS DISPONIBLES
        // 200, 100, 50, 20, 10, 5

        distribuerBillet(435);

        ON DEVRAIT OBTENIR LE TEXTE SUIVANT

        2x200, 1x20, 1x10, 1x5


## INSTALLER UN WORDPRESS

    SITE OFFICIEL
    https://wordpress.org/


    PAGE DE TELECHARGEMENT
    https://wordpress.org/download/


    LIEN DIRECT POUR AVOIR LA DERNIERE VERSION
    https://wordpress.org/latest.zip


    TELECHARGER LE FICHIER .zip
    LE DEZIPPER 
    ET ENSUITE COPIER LE DOSSIER wordpress
    DANS LE DOSSIER simplon/

    NORMALEMENT AVEC VOTRE NAVIGATEUR, POUR VOIR LA PAGE,
    IL FAUT ALLER SUR L'URL
    http://localhost/simplon/wordpress/


    WORDPRESS DEMANDE UNE BASE DE DONNEES
    => ON VA CREER DANS PHPMYADMIN UNE BASE DE DONNEES POUR WORDPRESS
    DANS UN NOUVEL ONGLET, ALLER SUR 
    http://localhost/phpmyadmin/
    ET CREER LA BASE DE DONNEES
    NOM DE LA BASE DE DONNEES:  wordpress
    CHARSET:                    utf8mb4_general_ci


    AVEC WORDPRESS, ON VIENT DE PRENDRE PLUS D'1 MILLION DE LIGNES DE CODE !!!
    => PLUS DE 3 SIECLES DE TRAVAIL POUR UNE PERSONNE...

    https://www.openhub.net/p/wordpress


## WORDPRESS.COM vs WORDPRESS.ORG

    LE CREATEUR DE WORDPRESS EST MATT MULLENWEG
    => ET IL A CREE UNE ENTREPRISE AUTOMATTIC
    => WORDPRESS EST OPEN SOURCE ET GRATUIT
    => WORDPRESS.ORG
    => ON PEUT EN FAIRE CE QU'ON VEUT
    => ET AUTOMATTIC UTILISE WORDPRESS.ORG 
        POUR SA PLATEFORME WORDPRESS.COM

    https://techcrunch.com/2019/09/19/automattic-raises-300-million-at-3-billion-valuation-from-salesforce-ventures/


## METHODE 1234 POUR MULTITACHES

    METHODE FACILE POUR REALISER PLUSIEURS TACHES

    10% + 20% + 30% + 40% = 100%

    PAR EXEMPLE:
    SI ON A UNE HEURE = 60 MINUTES

    10% = 6 MINUTES
    20% = 12 MINUTES
    30% = 18 MINUTES
    40% = 24 MINUTES

    A REPARTIR ENTRE LES DIFFERENTES TACHES

    EXEMPLE:
    ON A UNE HEURE ET DEMI DISPONIBLE
    => 90 MINUTES
    IL FAUT ESSAYER DE TRAVAILLER SUR PLUSIEURS SUJETS DANS CES 90 MINUTES

    WORDPRESS
    FONCTIONS
    CSS
    PROJET CV

    90 MINUTES => 100%

    9 MINUTES  => 10%   => WORDPRESS
    18 MINUTES => 20%   => PROJET CV
    27 MINUTES => 30%   => CSS
    36 MINUTES => 40%   => FONCTIONS


## CERTIFICATION OPQUAST

    QUALITE WEB
    https://www.opquast.com/

    QCM A PREPARER...



































































