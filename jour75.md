# Jour 75

## Planning du jour : 
### Ce matin : installation de Laravl

### Cet après midi : 
? Dépend du temps d'installation de laravel. 

## Ressources : 
La documentation de Laravel : https://laravel.com/docs/7.x


Sur vos systèmes Linux, vous avez 2 versions de PHP. 
Vous pouvez l'observer en tapant la commande suivante : 
```
whereis php
```
Vous verrez certainement : 
/etc/bin/php 
/opt/lampp/bin/php

On ne travillera pas dans le répertoire htdocs, nous utiliserons le serveur de développement intégré à laravel. 

Nous allons installer les paquets pré-requis : 
```
sudo apt install php php-xml php-pdo composer php-mbstring php-tokenizer php-json
```

Ensuite, on va choisir un répertoire pour l'installation du projet laravel. Le repétoire que vous souhaitez tant que : 
 - Vous vous en souvenez et parvenez à y accéder facilement
 - qui N'EST PAS LE RÉPERTOIRE htdocs

 Pour créer un projet laravel : 
```
composer create-project --prefer-dist laravel/laravel simplon-laravel
 ```
Remarque : Composer est gestionnaire de php avec gestion de dépendances. 

ON initialise le dépôt git en local :
 ```
 git init
 git add .
 git commit -m "Création projet laravel - first commit"
 ```

 Créer le repository sur github et copier l'url 
On ajout notre nouveau repository au git de notre projet  
 ```
 git remote add origin http://github/????????
 ```

 On  peut vérifer que ça a fonctoinné en tapant la commande : 
 ```
 git remote -v 
 ``` 

 On peut mainteant faire note premier push 
 ```
 git push origin master
 ```

 git pull --allow-unrelated-histories

Pour lancer le serveur, on utilise la commande artisan qui est la boîte à outil de Laravel : 
```
php artisan serve
```
si vous avec une erreur 500, vous pouvez lancer la commande : 
```
php artisan key:generate
```


Création d'un fichier de base de donnée sqlite : 
on va créer un un fichier dans le répertoire database
``` 
touch database/database.sqlite
```

Il faut aussi installer le binaire sqlite sur le système : 
```
sudo apt install sqlite
```


pour installer facilement l'authentification : 
```
composer require laravel/ui
php artisan ui vue --auth
npm install && npm run dev
```

Oubli : driver php-sqlite3 :
```
sudo apt-get install php-sqlite3
```
sudo apt install sqlitebrowser

# Faux serveur smtp 
npm install maildev
Pour le lancer : 
 ./node_modules/maildev/bin/maildev
 Ou sinon on peut faire l'installation en global : 
 npm install -g maildev
 pour le lancer : 
 maildev


Configuration dans le fichier .env : 
```
MAIL_MAILER=smtp
MAIL_HOST=localhost
MAIL_PORT=1025
MAIL_USERNAME=null
MAIL_PASSWORD=null
MAIL_ENCRYPTION=null
#MAIL_FROM_ADDRESS=laravel@test.org
#MAIL_FROM_NAME="${APP_NAME}"
```