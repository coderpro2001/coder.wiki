## JOUR 32

## LIENS

    LIVESHARE

    https://prod.liveshare.vsengsaas.visualstudio.com/join?D990BB7F9FF854A551D7174B4A6CFD7E0F46

    ZOOM

    https://zoom.us/j/389389421?pwd=SS9YaXpFYU50NXBXWTdOMnRYMU9mUT09

## RESUME DE L'EPISODE PRECEDENT

## PROGRAMME DE LA JOURNEE

- Ajax mise en pratique
  - https://www.youtube.com/watch?v=E2VSL8x7nq0
- Ajax & PHP
- Parcours FreeCodeCamp
- Projets groupe

## Appli météo Ajax

Lien vers le tuto : https://www.youtube.com/watch?v=E2VSL8x7nq0

Tout l'intérêt de ce petit tuto est de travailler la technologie AJAX (Asynchronous Javascript And XML), de comprendre son fonctionnement et le traitement des réponses que vous allez recevoir.

Ce que vous verrez dans ce tuto :

- Ajax (évidemment) avec l'utilisation de l'API Fetch
- Le fonctionnement des API (Application Programmable Interface)
- Création d'une clé d'API (pour établir une connexion)
- Enchaînement des requêtes asynchrones (on contacte une ressource, elle renvoie un résultat et on utilise ce résultat pour faire une autre requête)
- Utilisation d'une librairie d'icônes

Récap des liens API :

Pour récupérer notre adresse IP

- ipify : https://api.ipify.org?format=json

Pour récupérer le nom de la ville qui correspond à l'adresse IP

- ipstack : http://api.ipstack.com/{ADRESSE_IP}?access_key={CLE_API}

Pour récupérer les infos météo de la ville

- openWeatherMap : http://api.openweathermap.org/data/2.5/weather?q={NOM_DE_LA_VILLE}&appid={CLE_API}&lang=fr&units=metric

### Résolution des problèmes

Ce matin en essayant de contacter les API utilisées dans le tuto, vous avez rencontré des problèmes.

En effet, une API a migré et les résultats qu'elle retourne maintenant ont changé ce qui implique que nous devons en tenir compte et adapter notre code.

Ce cas n'est pas une exception, les conditions d'utilisation, les conditions d'accès peuvent changer avec le temps, impliquant que le code qui les utilise pourrait ne plus fonctionner de la même manière. Il arrive même que certaines API disparaissent purement et simplement.

Il faut être vigilant à ça et être en mesure d'identifier le problème pour le traiter. Ca fera partie de votre travail de développeu.r.se.

En l'occurence ici quel est le problème ?

L'API ipstack (anciennement freegeoip) renvoie un nom de ville qui peut être mal formaté, par ex `Marseille 01` si on passe l'adresse IP de Marseille.

Il va donc falloir prendre en compte ce cas et formater la chaîne pour qu'elle corresponde à ce qu'on attend.

#### Etapes :

1.  on utilise la méthode `split()` de js qui permet de découper une chaîne de caractères en sous-chaînes en fonction d'un séparateur et retourne un `tableau`.

Ici ce qu'on recherche c'est les morceaux de la chaîne séparés par des espaces.

Par ex : `const stringArray = string.split(" ");`

2.  on va chercher le premier élément dans le tableau, celui qui est à l'index `0` et qui contient le nom de la ville

Par ex : `const cityName = stringArray[0];`

3.  on s'assure que le nom de la ville est en minuscule pour limiter les risques d'erreur

Par ex : `const formattedCityName = cityName.toLowerCase();`

En js on a la possibilité de `chaîner` les méthodes, donc on aurait pu écrire le code précédent sur une seule ligne :

Par ex : `const formattedCityName = string.split(" ")[0].toLowerCase();`

On pourrait aussi extraire ce code dans une fonction utilitaire réutilisable
