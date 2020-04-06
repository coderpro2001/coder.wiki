## LIEN LIVESHARE JEUDI

https://prod.liveshare.vsengsaas.visualstudio.com/join?948D3971A5DCD013C7817767F2C981253D99

## RESUME EPISODE PRECEDENT

ON A COMMENCE A CREUSER PLUS EN DETAILS LES FONCTIONS
=> PROGRAMMATION FONCTIONNELLE
=> FONDAMENTAL POUR LE DEVELOPPEUR
=> GENERAL A LA PLUPART DES LANGAGES

DANS L'APRES MIDI, ON A INSTALLE WORDPRESS SUR NOTRE ORDINATEUR
=> CODER DE ZERO UN BLOG
=> UTILE DE COMPARER AVEC WORDPRESS, 
    QUI EST HISTORIQUEMENT UN OUTIL DE BLOG

    https://www.openhub.net/p/wordpress

    POUR INSTALLER WORDPRESS EN FRANCAIS
    https://fr.wordpress.org/


    https://fr.wordpress.org/download/


    https://fr.wordpress.org/latest-fr_FR.zip


    DEZIPPER ET COPIER LE DOSSIER wordpress DANS simplon
    ET ALLER DANS LE NAVIGATEUR A CETTE URL

    http://localhost/simplon/wordpress/

    DANS PHPMYADMIN, CREER UNE DATABASE wordpress 
    AVEC LE CHARSET utf8mb4_general_ci

    ET ENSUITE SUIVRE LES INSTRUCTIONS...


## POUR AUJOURD'HUI, QUEL CHEMIN ON VISITE ?

    * WORDPRESS
    * BLOG DE ZERO (CREATE, READ, IL MANQUE LE UPDATE ET DELETE)
    * => FONCTIONS (EN PHP, EN JS)


    // DECLARER / DEFINIR DES FONCTIONS
    // CODE EN ATTENTE
    // ON PEUT DONNER UNE VALEUR PAR DEFAUT AUX PARAMETRES
    // UN PARAMETRE EST UNE VARIABLE "LOCALE"
    function effacer ($entree1, $entree2, $entree3 = "valeur par défaut")
    {
        // ICI LE DEV ECRIT SON CODE

        return $valeurSortie;
    }

    // APPELER LA FONCTION
    // => LE CODE A L'INTERIEUR DE LA FONCTION EST ACTIVE
    effacer("valeur1", "valeur2");
    // PHP VA FAIRE $entree1 = "valeur1" ET $entree2 = "valeur2"
    // COMME JE N'AI PAS FOURNI DE VALEUR A $entree3 ALORS PHP GARDE LA VALEUR PAR DEFAUT
    // $entree3 = "valeur par défaut"


    effacer("valeur1", "valeur2", "valeur3");
    // DANS CE CAS, PHP N'UTILISE PAS LA VALEUR PAR DEFAUT 
    // MAIS LA VALEUR FOURNIE A L'APPEL


## EXO SUR LES FONCTIONS

    CREER UNE FONCTION QUI PREND EN PARAMETRE UN TABLEAU DE NOMBRE
    ET QUI RENVOIE COMME RESULTAT LA SOMME DE TOUS LES NOMBRES

    // DEFINITION DE LA FONCTION
    function additionner ($tabNombre)
    {
        // ICI IL FAUT AJOUTER VOTRE CODE POUR REALISER LE TRAVAIL...
        $resultat = 0;
        // ON PARCOURT CHAQUE NOMBRE DANS LE TABLEAU
        foreach($tabNombre as $nombre)
        {
            $resultat += $nombre;
        }

        return $resultat;
    }

    // APPEL DE LA FONCTION
    $somme = additionner([ 3, 6, 7, 8 ]);   // 24

    echo "<h1>LE RESULTAT EST $somme</h1>";


    // CREER UNE FONCTION QUI RENVOIE LE PRODUIT DES NOMBRES DANS UN TABLEAU



## MODULO: RESTE DE LA DIVISION

    % DONNE LE RESTE DE LA DIVISION

    18 % 4 = 2;

    CAR ON A 18 = 4 * 4 + 2;
