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

    LA PROGRAMMATION PERMET DE RANGER SON CODE DANS DES FONCTIONS
    => BIEN POUR DES PROJETS AUTOUR DE 10.000/100.000 DE CODE
    => PAS ASSEZ SUFFISANT ACTUELLEMENT

    POUR GERER DES PLUS GORS VOLUMES DE CODE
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


    => count
    => https://www.php.net/manual/fr/function.count.php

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

    EN PROGRAMMATION ORIENTE OBJET, ON DEVRA RANGER SON CODE DANS DES METHODES => UNE METHODE EST UNE FONCTION RANGEE DANS UNE CLASSE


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


## EXERCICE DE FONCTIONS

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




























