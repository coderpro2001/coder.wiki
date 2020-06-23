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
sudo apt install php php-xml php-pdo composer php-mbstring php-tokenizer php-json php-sqlite3 sqlitebrowser sqlite
```
Après cette installation, il se peut que vous n'arriviez plus à accéder à votre localhost contenant wordpress. C'est parcequ'un autre apache a été installé.  
Pour corriger cela, on va le stopper, le désactiver et realncer lampp
``` 
sudo systemctl stop apache2
sudo systemctl disable apache2
sudo /etc/init.d/lampp start
```


Ensuite, on va choisir un répertoire pour l'installation du projet laravel. Le repétoire que vous souhaitez tant que : 
 - Vous vous en souvenez et parvenez à y accéder facilement
 - qui N'EST PAS LE RÉPERTOIRE htdocs

 Pour créer un projet laravel : 
```
composer create-project --prefer-dist laravel/laravel simplon-laravel
 ```
Remarque : Composer est gestionnaire de php avec gestion de dépendances. 

On initialise le dépôt git en local :
 ```
 git init
```
On modifie le fichier .git/config pour y ajouter les champs suivants :
Créer le repository sur github SANS CREER LE FICHIER README.md 

 ```
[remote "origin"]
    url = https://Username:Password@github.com/username/simplon-laravel.git
    fetch = +refs/heads/*:refs/remotes/origin/*
[branch "master"]
    remote = origin
    merge = refs/heads/master
[user]
    name = username
    email = username@gmail.com
 ```

On synchronise le repository. 
```
git pull
```
On prépare pour le push 
```
 git add .
 git commit -m "Création projet laravel - first commit"
 ```

 On peut mainteant faire note premier push 
 ```
 git push origin master
 ```

### Lancement d'un serveur de développement local 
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
Configuration du fichier .env

##### Pour Windows ######
#DB_CONNECTION=mysql
#DB_HOST=127.0.0.1
#DB_PORT=3306
#DB_DATABASE=laravel_db
#DB_USERNAME=root
#DB_PASSWORD=
#########################

##### Pour linux ####
DB_CONNECTION=sqlite
DB_DATABASE=/chemin_absolu_de_votre_projet???/simplon-laravel/database/database.sqlite
DB_FOREIGN_KEYS=true
#####################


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