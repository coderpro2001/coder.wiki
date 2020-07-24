# Sass (Syntactically Awesome Style Sheets)

## Qu'est-ce c'est que Sass ?

Sass est un pré processeur CSS qui est utilisé pour générer le code CSS final de votre application. Il en existe d'autres (Less, Stylus ...) mais Sass est le plus utilisé.

Lorsqu'on utilise Sass, **on ne crée pas directement de fichiers CSS**. On crée des fichiers `.scss` ou `.sass` en fonction de la syntaxe choisie, qui seront **compilés** en fichiers CSS.

**Attention** : le fichiers `.scss` ou `.sass` ne sont pas compris par le navigateur et doivent impérativement être compilés.

Pour travailler en Sass, il faut donc utiliser un compilateur qui va faire ce travail.

## Pourquoi utiliser Sass ?

Sass apporte des fonctionnalités supplémentaires au CSS (variables, nesting, mixins, fonctions ...) et permet en phase de développement d'écrire un code plus clair et facilement maintenable.

## Comment utiliser Sass dans votre application ?

Doc Sass : https://sass-lang.com/install

Il existe différentes approches pour compiler vos fichiers `.scss` ou `.sass` :

1. Installation via `npm`

Rendez-vous dans votre dossier de travail :

`cd chemin/vers/mon/dossier`

Puis `npm init` pour initialiser npm et créer un fichier `package.json` qui va contenir les scripts et dépendances du projet

Lancer la commande `npm install -D sass` pour installer Sass en tant que dépendance de développement. Vous n'en aurez pas besoin lorsque votre application sera en production.

Si vous ouvrez le fichier `package.json` vous verrez qu'une nouvelle propriété "devDependencies" a été ajoutée avec la version Sass correspondante qui a été installée :

```JSON
"devDependencies": {
    "sass": "^1.26.10"
  }
```

Ici la version "^1.26.10" est un exemple et elle peut bien sûr varier.

On peut maintenant créer un script dans `package.json` qui va lancer Sass en mode `watch`, c'est à dire que les fichiers Sass seront automatiquement recompilé à chaque fois qu'un changement dans votre code est détecté (assez pratique) :

```JSON
"scripts": {
    "watch": "sass --watch sass:css"
  }
```

Ce script peut maintenant être lancé par la commande `npm run watch`. Il va observer les changements dans tous les fichiers `.scss` ou `.sass` dans le répertoire `sass` de votre application et les compiler dans le dossier `css` qui sera automatiquement créé s'il n'existe pas.

On peut bien sûr modifier la structure de dossiers/fichiers en fonction de ses besoins.

Il faut maintenant lier le fichier CSS compilé aux pages HTML qui vont l'utiliser.

**Attention** : c'est bien vers le fichier CSS que va pointer la balise `<link>`

2. Installation globale et utilisation en ligne de commande (CLI)

L'installation globale rendra l'application Sass utilisable partout dans votre système et ne sera pas liée à un projet en particulier :

`npm install -g sass`

Il se paut que vous deviez utiliser `sudo` si vous n'avez pas les droits nécessaires :

`sudo npm install -g sass`

Rendez-vous maintenant à la racine de votre dossier de travail avec `cd`, puis tapez la commande qui correspond :

- pour compiler manuellement :

`sass style.scss style.css`

Cette commande va compiler le fichier style.scss à la racine de votre projet en un fichier CSS.

Vous pouvez aussi compiler le contenu d'un dossier et spécifier l'endroit où doivent être sauvegardés vos fichiers CSS :

`sass sass:css`

Cette commande va compiler le contenu du dossier sass dans le dossier css.

- pour compiler automatiquement :

`sass --watch sass:css`

Cette commande va observer les changements dans le code des fichiers `.scss` ou `.sass` du dossier sass et compiler le contenu dans le dossier css.

**Attention** : si vous utilisez la ligne de commande, vous ne devez pas fermer le terminal sinon le processus s'arrêtra et vous devrez le relancer.

3. Utilisation de l'extension VS Code **Live Sass Compiler**

Cette extension très pratique vous permet de compiler vos fichiers sass directement depuis VS Code

Il faudra faire une petite modification dans le fichier de configuration VS Code pour adapter l'extension à vos besoins :

Lien vers un tuto : https://nouvelle-techno.fr/actualites/live-coding-introduction-a-sass

```JSON
"liveSassCompile.settings.formats": [{
    "format": "expanded",
    "extensionName": ".css",
    "savePath": "~/../css/"
    },
    {
    "format": "compressed",
    "extensionName": ".min.css",
    "savePath": "~/../css/"
    }
],
```

Dans cet exemple l'extension va compiler dans le dossier CSS une version normale du CSS ainsi qu'une version minifiée.

Pour lancer le suivi des fichiers, il ne reste qu'à cliquer sur `Watch Sass` en bas de la fenêtre VS Code.

4. Vous pouvez aussi télécharger directement les fichiers Sass dans votre projet

## Les principaux apports de Sass

1. Les variables

Les variables existent déjà en CSS, mais Sass permet d'en simplifier l'utilisation :

- CSS

```CSS
/* définition d'une variable globale */
:root {
  --main-bg-color: lightcoral;
}

/* utilisation de cette variable pour définir la couleur du background pour le body */
body {
    background: var(--main-bg-color);
}
```

- Sass

```SCSS
// définition de la variable
$main-bg-color: lighcoral;

// utilisation
body {
    background: $main-bg-color;
}

```

2. Le nesting

Dans le cas d'un élément parent qui a plusieurs enfants, on va pouvoir définir les règles CSS des différents éléments en les imbricant :

```SCSS
// header est l'élément parent
header {
    padding: 1rem;
    // h1 et p sont les enfants de header
    h1 {
        font-size: 1.5rem;
        font-weight: 700;
        color: purple;
    }

    p {
            color: #000;

        // ici on spécifie une règle (p:hover) qui s'appliquera au survol de p
        &:hover {
            color: #333;
        }
    }
}
```

Le code CSS compilé :

```CSS
header {
    padding: 1rem;
}

header h1 {
    font-size: 1.5rem;
    font-weight: 700;
    color: purple;
}

header p {
    color: #000;
}

header p:hover {
    color: #333;
}
```

3. Les mixins

Les mixins sont des snippets de code réutilisables dans vos fichiers. Ils permettent d'éviter les répétitions.

Pour définir un mixin on utilise le mot clé `@mixin`.

Par exemple pour définir un mixin qui crée un bouton avec un style spécifique :

```SCSS
@mixin main-btn {
    text-align: center;
    border: 1px dotted #fff;
    border-radius: 5px;
    padding: 0.5rem 1rem;
    background: purple;
    color: #fff;
}
```

On pourrait maintenant ajouter un bouton qui a la classe `cta-btn` au `header` et lui appliquer ce style :

```SCSS
header {
    padding: 1rem;
    h1 {
        font-size: 1.5rem;
        font-weight: 700;
        color: purple;
    }

    p {
            color: #000;

        &:hover {
            color: #333;
        }
    }

    .cta-btn {
        @include main-btn;
    }
}
```

Les mixins, comme les fonctions, peuvent accepter des paramètres :

```SCSS
// ici dispalyFlex accepte 3 paramètres :
// $direction, $align, $justify
// on peut spécifier des valeurs par défaut en utilisant la notation $paramètre:valeur
@mixin displayFlex($direction:row, $align:center, $justify:center) {
    display: flex;
    flex-direction: $direction;
    justify-content: $justify;
    align-items: $align;
}
```

Exemples d'utilisation :

```SCSS
// sans paramètres (les paramètres par défaut sont utilisés)
@include displayFlex;

// en passant des paramètres
// ici on spécifie que la propriété flex-direction prend la valeur column
@include displayFlex($direction:column);
```

4. Les fonctions

A la différence des mixins qui ne sont que des snippets de code, les fonctions vont **OBLIGATOIREMENT** retourner un résultat.

A noter qu'on peut créer ses fonctions custom mais aussi utiliser des fonctions natives Sass.

Doc Sass : https://sass-lang.com/documentation

Syntaxe :

```SCSS
@function myFunction($param) {
    // code à exécuter

    // valeur de retour
    @return value;
}
```

**A noter** : pour utiliser les fonctions natives Sass il se peut que vous deviez importer les modules Sass correspondants grâce à la directive `@use`

Exemple :

```SCSS
// import du module sass:color
@use 'sass:color';

// ligntenColor est une fonction custom
@function lightenColor($color, $amount:20%) {
    // lighten est une fonction native Sass
    // on préfixe la fonction par le nom du module color qui a été importé
    @return color.lighten($color, $amount);
}

header {
    padding: 1rem;
    h1 {
        font-size: 1.5rem;
        font-weight: 700;
        color: ligthenColor(purple, 30%);
    }

    p {
            color: #000;

        &:hover {
            color: #333;
        }
    }

    .cta-btn {
        @include main-btn;
    }
}
```

5. Organisation des fichiers

Sass permet d'organiser ses fichiers et ainsi de faciliter la lisibilité et la maintenance du code.

Un cas concret serait de stocker les variables, mixins, fonctions dans des fichiers séparés et de les importer dans un fichier principal.

Comme ces fichiers vont être importés dans un fichier principal et ne seront pas compilés séparément.

Pour les distinguer, leur nom commence par un `_`, par exemple : `_variables.scss`.

**Attention** : que ce soit avec `@import` ou `@use`, quand on importe le fichier on ne mentionne ni le `_` ni l'extension.

Il existe 2 directives permettant d'importer des fichiers :

- **@import**

Cette directive prend en paramètre un chemin et importe le contenu d'un fichier à l'endroit où la directive est appelée.

Syntaxe : `@import 'chemin/vers/le/fichier';`

Par exemple pour importer un fichier '\_variables.scss' situé dans le dossier 'sass' :

`@import 'sass/variables';`

**Attention** : cette directive sera bientôt dépréciée en faveur de `@use` pour des raisons de performances et de conflits possibles de nommage.

- **@rule**

A la différence d' `@import`, `@use` traite les fichiers importés comme des modules et doit être appelée au tout début du fichier :

```SCSS
@use 'variables';

// suite du code
```

Le nom du module importé représente son namespace (et permet d'éviter les conflits de nommage par exemple).

Si le module `_variables.scss` contient par exemple une variable `$main-bg-color: purple;` on pourra y accéder dans le code en préfixant la variable par le nom du module :

```SCSS
@use 'variables';

body {
    background: variables.$main-bg-color;
}
```

Il est possible de donner un alias au namespace pour simplifier l'écriture du code :

```SCSS
@use 'variables' as v;

body {
    background: v.$main-bg-color;
}
```

Au final on pourrait avoir un code qui ressemblerait à ça dans le cas d'un projet :

```SCSS
@use 'partials/variables';
@use 'partials/functions';
@use 'partials/mixins';

// suite du code
```

**Attention** à l'ordre des imports !

Il s'agit juste là d'une introduction à Sass, il reste encore beaucoup à découvrir. N'hésitez pas à creuser le sujet et pratiquer.

# \#HaveFun \#HopeThatHelps
