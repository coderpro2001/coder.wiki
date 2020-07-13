# Jour 77

Lien Zoom :

https://us04web.zoom.us/j/74020449661?pwd=V2RCc1MrU0ViYzRCOFRyOFFZVEpnUT09

Lien Live Share

https://prod.liveshare.vsengsaas.visualstudio.com/join?B765B02F845B8325DECB11353240B9700F0E

## Planning du jour : toujours

## Récap des commandes npm (dans le terminal)

- Initialisation d'un nouveau projet node/npm :

> `npm init`

Un assistant vous demandera de donner quelques informations concernant votre projet (nom, description, version, auteur, etc...) puis créera un fichier `package.json` dans votre dossier de travail

Un petit raccourci pour gagner du temps : `npm init -y` qui initialisera le dossier projet avec des paramètres par défaut

- Démarrage et arrêt d'un serveur node :

> une fois que vous avez créé le fichier qui va contenir le code de votre serveur (ex: app.js) vous pouvez le démarrer en tapant `node nom_du_fichier`, par ex : `node app.js`

Pour arrêter le serveur : `ctrl + c`

- Installation de dépendances dans votre projet :

> dans le terminal (dans le dossier de travail) tapez `npm install nom_du_package`

Par ex pour installer express : `npm install express`

Pour installer simultanément plusieurs packages : `npm install express mysql`

Cette commande installera le package express dans votre projet et ajoutera une nouvelle entrée `dependencies` dans votre fichier `package.json` avec la référence de la version express installée

Tip : vous pouvez taper la commande raccourcie `npm i express` (i remplace install)

- Supprimer un package :

> `npm remove nom_du_package`

Cette commande supprimera le package de votre projet et mettra à jour le fichier `package.json`

- Redémarrage automatique du serveur :

Quand vous lancez votre serveur ( par exemple `node app.js`) il tournera avec la version du code existant au moment du lancement. Si vous modifiez votre code, il ne sera pris en compte que si vous l'arrêtez et le redémarrez.

Pour éviter ça, vous pouvez installer un package `nodemon` qui observera les changements effectués dans votre code et redémarrera le serveur à chaque fois qu'une modification sera détectée.

- - installation de nodemon : `npm i nodemon`

Une fois nodemon installé créez un `script` dans votre fichier `package.json` que vous lancerez avec la commande `npm run nom_du_script`

Par ex, création d'un script `dev` :

```
  "scripts": {
    "dev": "nodemon app.js"
  },
```

"dev" est le nom du script

"nodemon app.js" est la commande à exécuter.

Dans cet exemple, `npm run dev` va exécuter le code dans le fichier app.js en utilisant nodemon
