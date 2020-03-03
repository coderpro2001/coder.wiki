# LIEN POUR LE LIVESHARE

[https://prod.liveshare.vsengsaas.visualstudio.com/join?1B42EE4C031FAB6BAE3C25E4028E33FA35F3](https://prod.liveshare.vsengsaas.visualstudio.com/join?1B42EE4C031FAB6BAE3C25E4028E33FA35F3)

## RESUME DE L'EPISODE PRECEDENT

- Qu'est-ce qu'un objet en Javascript ?
- Comment créer un objet ?
- Comment accéder aux propriétés d'un objet ?
- Comment ajouter, modifier, supprimer des propriétés

## AJAX TIME !

### C'EST QUOI AJAX ?

AJAX signifie Asynchronous Javascript And XML.

Ce n'est pas un langage mais une technologie qui permet via javascript de communiquer avec un serveur de manière asynchrone (le code de la page continue de s'exécuter pendant que l'appel vers le serveur est effectué).

Elle est principalement utilisée pour apporter de l'interactivité au sein des pages d'une application web tout en économisant les ressources serveur.

### A QUOI ÇA SERT ?

AJAX permet entre autres de modifier le contenu d'une page sans avoir à la **recharger** totalement.

### COMMENT L'UTILISER ?

Vous pouvez utiliser 2 méthodes pour faire des appels AJAX :

- **XMLHttpRequest** : robuste et éprouvée, elle est supportée par tous les navigateurs même anciens. Elle a l'inconvénient d'être un peu plus complexe dans sa syntaxe

L'implémentation de XMLHttpRequest se fait en 4 étapes :

1. on crée une instance de l'objet XMLHttpRequest :

`const xhr = new XMLHttpRequest; // rappelez vous des constructeurs d'objets en JS`

2. on initialise la requête (mais on ne l'envoie pas encore) :

```
// la méthode **open()** prend au minimum 2 paramètres qui sont la **méthode** de la requête (get, post, put, patch, delete) et l'**url** de destination.

//Par défaut la requête sera **asynchrone** (non bloquante) mais on peut modifier ce comportement grâce à un 3ème paramètre (optionnel) qu'on peut mettre à **false**.

// 2 autres paramètres optionnels eux aussi peuvent être passé en cas d'authentification

xhr.open("GET", "https://api.le-systeme-solaire.net/rest/bodies/");
```

3. on utilise la propriété **onload** de l'objet XMLHttpRequest pour vérifier si la requête est terminée :

```
// la valeur de la propriété onload est une fonction qui sera exécutée lorsque la requête est terminée
xhr.onload = function() {

    // on vérifie si le serveur a renvoyé un code http 200 (succès)
    if(xhr.status === 200) {
    // code à exécuter
    }
}
```

4. on envoie la requête

`xhr.send();`

- **API Fetch** : plus récente et aussi bien supportée (93% de support, sauf IE...), elle est plus compacte et lisible

La méthode **fetch()** est basée sur des promesses. Chaque bloc d'instructions contenu dans la méthode **then()** ne sera exécuté que si la promesse précédente a été tenue.

**fetch()** prend au minimum en paramètre l'URL à contacter. Par défaut, la méthode sera **GET** :

```
fetch("https://api.le-systeme-solaire.net/rest/bodies/")
    // exécuté si l'URL a été contactée avec succès
    // dans ce cas comme on va effectuer une action on a besoin d'une fonction qui prend en paramètre la réponse                à la requête
    .then(function(response) {
        // on retourne la réponse au format **JSON** (Javascript Object Notation)ou au format **text()**
        return response.json() 
    }) 
    .then(function(data) {
        // on récupère l'objet **JSON** et on peut ensuite le traiter
        // dans cet exemple on l'affiche juste en console
        console.log(data) 
    })
```

### PROJETS

Vous avez à votre disposition sur Simplonline un petit brief projet pour vous habituer à manipuler AJAX en contactant une **API** (Application Programmable Interface)

### RESSOURCES

La doc Mozilla sur la technologie AJAX : [https://developer.mozilla.org/fr/docs/Apprendre/JavaScript/Client-side_web_APIs/Fetching_data](https://developer.mozilla.org/fr/docs/Apprendre/JavaScript/Client-side_web_APIs/Fetching_data)

L'objet XMLHttpRequest par Mozilla : [https://developer.mozilla.org/fr/docs/Web/Guide/AJAX/Premiers_pas](https://developer.mozilla.org/fr/docs/Web/Guide/AJAX/Premiers_pas)

L'objet XMLHttpRequest par Pierre Giraud : [https://www.pierre-giraud.com/javascript-apprendre-coder-cours/ajax-xmlhttprequest/](https://www.pierre-giraud.com/javascript-apprendre-coder-cours/ajax-xmlhttprequest/)

L'API Fetch par Mozilla : [https://developer.mozilla.org/fr/docs/Web/API/Fetch_API/Using_Fetch](https://developer.mozilla.org/fr/docs/Web/API/Fetch_API/Using_Fetch)

Le support de fetch dans les navigateurs : [https://caniuse.com/#search=fetch](https://caniuse.com/#search=fetch)

# Enjoy