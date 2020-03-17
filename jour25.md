## JOUR 25

LIEN ZOOM

https://zoom.us/j/706330105?pwd=Y3E4RmRKMzZLRS9JY0kvVkFlc3hOdz09

NOUVEAU LIEN LIVESHARE (MARDI APRES-MIDI APRES 15H22...)

https://prod.liveshare.vsengsaas.visualstudio.com/join?B947B0E6E0608EC1D9845389F567769C0AF7



## QUESTIONS ?


    * DEBUG A FAIRE SUR VOS CODES
    * INSTRUCTIONS SUR LES PRESENCES: CAPTURES D'ECRAN SUR DISCORD 4x PAR JOUR
        LE MATIN VERS           09H30
        APRES LA PAUSE VERS     11H15
        APRES LE DEJEUNER VERS  13H30
        APRES LA PAUSE VERS     15H45

    => VOUS DEVEZ ETRE PRESENT SUR DISCORD AVEC VOTRE STATUT EN VERT...

## PB DE LIVESHARE

    RE-ESSAYER PLUSIEURS FOIS...

## RESUME DE L'EPISODE PRECEDENT


    CRUD
    Create
    Read
    Update
    Delete

    => VOTRE JOURNEE DE DEVELOPPEUR TOURNE AUTOUR DE CES FONCTIONNALITES

    SI ON SE PLACE DANS LE PROJET D'ATTESTION
    PROPOSER UN SITE POUR GERER CES ATTESTATIONS

    LE CLIENT EST L'ETAT
    ET IL A BESOIN D'UN SITE POUR QUE LES GENS DECLARENT LEUR ATTESTATION
    ET UNE FOIS QU'UNE PERSONNE A DECLARE UNE ATTESTATION, ELLE RECOIT UN NUMERO
    ET ENSUITE, SI LA PERSONNE SORT ET SE FAIT CONTROLER, ALORS LES GENDARMES/POLICE DOIT POUVOIR VERIFIER CE NUMERO D'ATTESTATION
    ET L'ETAT A BESOIN DE POUVOIR GERER LA LISTE DE TOUTES LES ATTESTATIONS...

    EST-CE QUE VOUS POUVEZ PROPOSER UN SITE POUR REALISER CES FONCTIONNALITES ?

    NOM DE DOMAINE ET HEBERGEMENT => DEJA DISPONIBLE .gouv.fr

    LES CITOYENS DOIVENT POUVOIR RENTRER DES INFORMATIONS
    => SITE INTERNET => FORMULAIRE EN LIGNE

    ON NE PASSERA PAR UN CMS COMME WORDPRESS

    PAGE ACCUEIL QUI RECAPITULES LES INFOS IMPORTANTES
    PAGE POUR CREER L'ATTESTATION           => CITOYEN
    PAGE POUR VERIFIER L'ATTESTATION        => AUTORITES EN CAS CONTROLE
    PAGE ADMIN POUR GERER LES ATTESTATIONS  => ADMINISTRATIONS

    APPROCHE AGILE: DETERMINER LE MINIMUM POUR QU'ON PUISSE UTILISER LE SITE LE PLUS VITE POSSIBLE
    MVP: Minimum Viable Product
    => TERME DANS LE CONTEXTE DES STARTUPS
    => PRODUIT MINIMUM POUR DEMARRER UNE ACTIVITE ET AVOIR DES CLIENTS

    ** MODELISATION **

    IL FAUDRA UNE BASE DE DONNEES => 66 MILLIONS DE FRANCAIS
    => PERMET DE GERER AUTANT D'INFORMATIONS
    => ON VA CREER UNE DATABASE SQL     attestation
            ON VA CREER UNE TABLE SQL       declaration
                DANS LA TABLE, IL FAUT CREER DES COLONNES POUR MEMORISER LES INFOS DES DECLARATIONS
                    id                  INT     INDEX=PRIMARY   A_I
                    nom                 VARCHAR(160)    
                    prenom              VARCHAR(160)
                    adresse             TEXT
                    raison              TEXT
                    numero              VARCHAR(160)
                    dateDeclaration     DATETIME
                    ...

    ** MAQUETTE DU SITE **

    DETERMINER LES PAGES DU SITE

    index.php           => PAGE ACCUEIL QUI RECAPITULE LES INFOS IMPORTANTES
    attestation.php     => PAGE POUR CREER L'ATTESTATION           => CITOYEN
    (POSSIBILITE DE FAIRE UN ONEPAGE POUR RASSEMBLER LES 2 SECTIONS... MAIS PAS VOTE MAJORITAIRE...)

    verifier.php        => PAGE POUR VERIFIER L'ATTESTATION        => AUTORITES EN CAS CONTROLE
    admin.php           => PAGE ADMIN POUR GERER LES ATTESTATIONS  => ADMINISTRATIONS


    ** ON DETAILLE ENSUITE CHAQUE PAGE **

    index.php

        LOGO DE L'ETAT          => IDENTITE VISUELLE => ON EST SUR UN SITE OFFICIEL
        MENU                    => POUR ALLER VERS LA PAGE DES DECLARATIONS D'ATTESTATION

        SECTION POUR INFORMER

        FOOTER
            LIENS VERS D'AUTRES SITES OU PAGE DE L'ETAT

    attestation.php

        HEADER
            LOGO DE L'ETAT          => IDENTITE VISUELLE => ON EST SUR UN SITE OFFICIEL
            MENU                    => POUR ALLER VERS LA PAGE DES DECLARATIONS D'ATTESTATION

        SECTION AVEC FORMULAIRE A REMPLIR PAR LES CITOYENS
        LA PERSONNE DOIT RENSEIGNER CES INFORMATIONS
            EN HTML
            input name="nom"                 VARCHAR(160)    
            input name="prenom"              VARCHAR(160)
            textarea name="adresse"             TEXT
            select  name="raison"
            => LA PERSONNE CHOISIT UNE RAISON DANS UNE LISTE

            AUTRE POSSIBILITE...
            textarea name="raison"              TEXT
            => LA PERSONNE ECRIT SON TEXTE
            
            BOUTON ENREGISTRER MA DECLARATION

                    => SCENARIO: QUAND LE CITOYEN A ENREGISTRE SA DECLARATION
                    => ON LUI AFFICHE SON NUMERO D'ATTESTATION
                    => LE CITOYEN DOIT LE MEMORISER POUR LE FOURNIR EN CAS DE CONTROLE

                => COTE TRAITEMENT DU FORMULAIRE: IL FAUDRAIT EFFECTUER DES VERIFICATIONS POUR EVITER LES ABUS...

        FOOTER
            LIENS VERS D'AUTRES SITES OU PAGE DE L'ETAT

    verifier.php

        HEADER
            LOGO DE L'ETAT          => IDENTITE VISUELLE => ON EST SUR UN SITE OFFICIEL
            MENU                    => POUR ALLER VERS LA PAGE DES DECLARATIONS D'ATTESTATION

        SECTION POUR VERIFIER   => SCENARIO UN POLICIER VA VERIFIER UN NUMERO DE ATTESTATION
            FORMULAIRE DE VERIFICATION
                AVEC UN CHAMP POUR ENTRER UN NUMERO D'ATTESTATION
                EN HTML
                input type="text" name="numero"              VARCHAR(160)

        FOOTER
            LIENS VERS D'AUTRES SITES OU PAGE DE L'ETAT


    admin.php

        SECURITE: (IMPORTANT) IL FAUT QUE SEULEMENT CERTAINES PERSONNES PUISSENT UTILISER CETTE PAGE...
                => ECRAN DE LOGIN POUR ENTRER LE PASSWORD

        HEADER
            LOGO DE L'ETAT          => IDENTITE VISUELLE => ON EST SUR UN SITE OFFICIEL
            MENU                    => POUR ALLER VERS LA PAGE DES DECLARATIONS D'ATTESTATION

        SECTION AVEC LA LISTE DES ATTESTATIONS
            => AVEC LE NOMBRE POTENTIEL (60 MILLIONS...)
            => PAGINATION   POUR AFFICHER SEULEMENT UNE PARTIE A CHAQUE FOIS


                SI ON A 1.000 ATTESTATIONS
                => ON VA EN AFFICHER SEULEMENT 100 PAR PAGE
                => IL FAUDRA 10 PAGES POUR PARCOURIR TOUTES LES ATTESTATIONS


        FOOTER
            LIENS VERS D'AUTRES SITES OU PAGE DE L'ETAT



## ON COMMENCE A CODER


    AVEC PHPMYADMIN, ON VA CREER LA BASE DE DONNEES
    
    IL FAUDRA UNE BASE DE DONNEES => 66 MILLIONS DE FRANCAIS
    => PERMET DE GERER AUTANT D'INFORMATIONS
    => ON VA CREER UNE DATABASE SQL     attestation
            ON VA CREER UNE TABLE SQL       declaration
                DANS LA TABLE, IL FAUT CREER DES COLONNES POUR MEMORISER LES INFOS DES DECLARATIONS
                    id                  INT     INDEX=PRIMARY   A_I
                    nom                 VARCHAR(160)    
                    prenom              VARCHAR(160)
                    adresse             TEXT
                    raison              TEXT
                    numero              VARCHAR(160)
                    dateDeclaration     DATETIME
                    ...

    ATTENTION:
    LE FORMAT DATETIME SQL DOIT OBLIGATOIREMENT 
    DONNER LES INFOMATIONS AVEC CE FORMAT
        2020-03-17 11:42:0
    
    ENSUITE, ON PEUT COMMENCER A CODER NOS PAGES
    => HTML ET CSS

    ON VA CREER UN DOSSIER POUR NOTRE PROJET
    => attestation
    ET DANS CE DOSSIER ON VA CREER UN FICHIER .php PAR PAGE
        index.php
        attestation.php
        verifier.php
        admin.php


    ON COMMENCE A CODER LA PAGE index.php
    EN HTML 
    ET ON VERIFIE LE RESULTAT DANS LE NAVIGATEUR
    (CHEZ MOI...)
    http://localhost/simplon/coder/attestation/    


```php
<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>DECLARATION DE SORTIES</title>
    <link rel="stylesheet" href="assets/css/style.css">
</head>
<body>
    <header>
        <h1>SITE POUR DECLARER VOS SORTIES</h1>
        <img src="assets/img/logo.svg" alt="logo">
        <nav>
            <a href="index.php">accueil</a>
            <a href="attestation.php">attestation</a>
        </nav>
    </header>
    <main>
        <section>
            <h2>COMMENT OBTENIR VOTRE ATTESTATION</h2>
            <p>Lorem ipsum dolor sit amet consectetur adipisicing elit. Atque quisquam libero eius illo, aperiam placeat obcaecati distinctio eaque? Sequi rerum deserunt aut minima! Dolores illo accusamus cupiditate esse rem dolorem.</p>
        </section>
    </main>
    <footer>
        <!-- POUR NOUS DEV, POUR NAVIGUER PLUS FACILEMENT ENTRE LES PAGES -->
        <nav>
            <a href="verifier.php">verifier</a>
            <a href="admin.php">admin</a>
        </nav>

    </footer>

    <script src="assets/js/app.js"></script>
</body>
</html>
```

    ET POUR TRAVAILLER SUR LES AUTRES PAGES 
    ET REUTILISER LES PARTIES COMMUNES, ON PEUT DECOUPER EN TRANCHES...


## NOTE: DANS LE CONTEXTE DES STARTUPS, ON PARLE DE LANDING PAGE

    ON PEUT RAPIDEMENT CREER UNE PAGE 
    AVEC DES MOTS CLES 
    => MOTEURS DE RECHERCHE POUR REFERENCER LE SITE AVEC CES MOTS CLE
    AVEC UN FORMULAIRE D'INSCRIPTION A LA NEWSLETTER
    => COLLECTER DES EMAILS DE VISITEURS INTERESSES


## SUR LES FORMULAIRES: CHOIX EXCLUSIFS, MULTIPLES, etc...


BALISES HTML
    select
        option
        option

    input type="radio"

    input type="checkbox"

## PAGE attestation.php


    AJOUTER LE CODE HTML ET CSS POUR LE FORMULAIRE

```php

        <section>
            <h2>FORMULAIRE DE DECLARATION POUR ATTESTATION</h2>
            <form action="" method="POST">
                <input type="text" name="nom" required placeholder="votre nom">
                <input type="text" name="prenom" required placeholder="votre prenom">
                <textarea name="adresse" cols="60" rows="6" required placeholder="votre adresse"></textarea>
                <h3>cocher la raison de votre déplacement</h3>

                <label>
                    <input type="radio" name="raison" required value="courses alimentaires">
                    <span>courses alimentaires</span>
                </label>

                <label>
                    <input type="radio" name="raison" required value="travail">
                    <span>travail</span>
                </label>

                <label>
                    <input type="radio" name="raison" required value="aide aux proches">
                    <span>aide aux proches</span>
                </label>

                <label>
                    <input type="radio" name="raison" required value="necessité médicale">
                    <span>nécessité médicale</span>
                </label>

                <label>
                    <input type="radio" name="raison" required value="necessité familiale">
                    <span>necessité familiale</span>
                </label>

                <label>
                    <input type="radio" name="raison" required value="sortie sport individuel">
                    <span>sortie sport individuel</span>
                </label>

                <button type="submit">enregistrer ma déclaration</button>
            </form>
        </section>


```


        
## TRAITEMENT EN PHP DU FORMULAIRE

    QUAND LE VISITEUR VA CLIQUER SUR LE BOUTON
    LE NAVIGATEUR VA ENVOYER LES INFORMATIONS
    => LE SERVEUR EN PHP 

    DOIT RECUPERER LES INFOS
    DOIT VERIFIER ET VALIDER LES INFOS
    DOIT ENREGISTRER DANS LA TABLE SQL


## SQL POUR INSERT

    INSERT INTO `declaration` 
    (`id`, `nom`, `prenom`, `adresse`, `raison`, `numero`, `dateDeclaration`) 
    VALUES 
    (NULL, 'test1', 'test2', 'test3', 'test4', 'test5', '2020-03-17 00:00:00');


    VERSION SIMPLIFIEE AVEC TOKENS 
    (JETONS POUR MARQUER LES EMPLACEMENTS OU ON DOIT REMPLACER PAR LES VALEURS)


    INSERT INTO declaration
    (nom, prenom, adresse, raison, numero, dateDeclaration) 
    VALUES 
    (:nom, :prenom, :adresse, :raison, :numero, :dateDeclaration) 
