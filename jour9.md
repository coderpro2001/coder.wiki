## JOUR 9

## LIEN LIVE SHARE MERCREDI

NOUVEAU LIEN POUR CET APRES-MIDI

https://prod.liveshare.vsengsaas.visualstudio.com/join?A2CBA5C6F293CEE7346EAE8BEB18D143E185


## RESUME EPISODE PRECEDENT


PHP COMME LANGAGE DE PROGRAMMATION
=> SITE DYNAMIQUE
=> PHP VA CREER LE CODE HTML EN S'ADAPTANT AU CONTENU

VARIABLES 
VALEURS
OPERATEURS
STRUCTURES DE CONTROLE : CONDITIONS if...else...
STRUCTURES DE CONTROLE : BOUCLES while for foreach

## TABLEAUX ASSOCIATIFS


HIER ON A VU LES TABLEAUX AVEC DES INDICES
=> TABLEAUX ORDONNES

// TABLEAU ORDONNE AVEC DES INDICES
// ATTENTION: LES INDICES COMMENCENT A 0
$panier = [ "produit1", "produit2", "produit3" ];

DANS PHP (PAS DANS JS...)
ON A AUSSI DES TABLEAUX ASSOCIATIFS
ON VA POUVOIR RANGER DES PAIRES D'INFORMATIONS

$tableauAssociatif = [
    // "cle"    => "valeur"
    "produit1" => 2, 
    "produit2" => 5, 
    "produit3" => 8
    ];


$panierLegume  =
[
    "potiron"           => "1kg",
    "pomme de terres"   => "3kg",
];

LES CLES SONT DES TEXTES ET DOIVENT ETRE UNIQUES
=> CAR LES CLES SERVENT A DISTINGUER LES ELEMENTS
LES VALEURS ON PEUT UTILISER CE QU'ON VEUT...

$utilisateur = [
    "nom"           => "robert",
    "prenom"        => "david",
    "mot-de-passe"  => "1234",
    "age"           => 30,
    "payant"        => true,
];

// NOTE: ON UTILISE , POUR SEPARER LES VALEURS
// ET ON UTILISE ; POUR SEPARER LES INSTRUCTIONS

SI ON AVAIT UTILISE UN TABLEAU ORDONNE
ON AURAIT PERDU DE L'INFORMATION UTILE

$tableauOrdonne = [ "robert", "david", "1234", 30, true ];
           // INDICE  0         1       2       3   4


## COMMENT ON ACCEDE A UN ELEMENT DANS LE TABLEAU ASSOCIATIF

    // LECTURE
    // ON UTILISE LA CLE POUR RETROUVER LA VALEUR CORRESPONDANTE
    $age            = $utilisateur["age"];
    $motDePasse     = $utilisateur["mot-de-passe"];

    // JE COPIE LA VALEUR ASSOCIEE A LA CLE "nom" DANS LE TABLEAU ASSOCIATIF $utilisateur
    // DANS UNE NOUVELLE VARIABLE $nom
    $nom            = $utilisateur["nom"];

    echo $nom;  // "robert"

## COMMENT ON CHANGE LA VALEUR D'UN ELEMENT DANS UN TABLEAU ASSOCIATIF

    // ECRITURE
    $utilisateur["payant"]       = false;
    $utilisateur["mot-de-passe"] = "abcd";

## ON PEUT AJOUTER DES ASSOCIATIONS SUPPLEMENTAIRES

    // ON PEUT AJOUTER DES INFORMATIONS SUPPLEMENTAIRES
    $utilisateur["ville"] = "marseille";



## COMMENT JE PEUX PARCOURIR TOUS LES ELEMENTS D'UN TABLEAU ASSOCIATIF

    ON VA UTILISER foreach
    QUI VA PARCOURIR TOUS LES ELEMENTS UN PAR UN
    (GENERALEMENT, IL GARDE L'ORDRE DANS ON A AJOUTE LES ELEMENTS...)


    foreach($utilisateur as $valeur)
    {
        echo "<h4>$valeur</h4>";
    }


## FORMULAIRE DE CONTACT

        <form action="url-qui-recoit-les-infos.php" method="GET">
            <input type="text" name="nom" placeholder="entrez votre nom" required>(*)
            <input type="email" name="email" placeholder="entrez votre email"required>(*)
            <textarea name="message" cols="60" rows="8" maxlength="1000" placeholder="entrez votre message" required></textarea>
            <button type="submit">envoyer votre message</button>
        </form>


    http://localhost:81/simplon/coder/onepage/url-qui-recoit-les-infos.php?nom=zakaria&email=za%40yahoo.fr&message=bonjour


    url-qui-recoit-les-infos.php => CE QU'ON A MIS DANS LE HTML action="url-qui-recoit-les-infos.php"

    ?   => PARCE QUE ON A MIS DANS LE HTML method="GET"

    nom=zakaria             => EN HTML name="nom"
    &                       => AVEC GET, LE NAVIGATEUR SEPARE LES INFORMATIONS AVEC &
    email=za%40yahoo.fr     => EN HTML name="email"
    &
    message=bonjour         => EN HTML name="message"

    => PARAMETRES GET DANS LES URLS




## ORGANISATION DU CODE EN MVC

COMME ON VA AVOIR DE PLUS EN PLUS DE CODE PHP
ON VA L'ORGANISER SUIVANT LA RECOMMENDATION MVC
Model
View
Controller

C'EST POUR CA QU'ON VA 3 SOUS DOSSIERS DANS php
    php/model/
    php/view/
    php/controller/



































