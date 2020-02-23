# LIEN POUR LE LIVESHARE

[https://prod.liveshare.vsengsaas.visualstudio.com/join?0BEFAC3D9436C4547C6189F1E89DD47A4257](https://prod.liveshare.vsengsaas.visualstudio.com/join?0BEFAC3D9436C4547C6189F1E89DD47A4257)

## RESSOURCES

Les objets en Javascrip by Mozilla : [https://developer.mozilla.org/fr/docs/Web/JavaScript/Guide/Utiliser_les_objets](https://developer.mozilla.org/fr/docs/Web/JavaScript/Guide/Utiliser_les_objets)

Génération d'un nombre aléatoire en JS : [https://developer.mozilla.org/fr/docs/Web/JavaScript/Reference/Objets_globaux/Math/random](https://developer.mozilla.org/fr/docs/Web/JavaScript/Reference/Objets_globaux/Math/random)

## LES OBJETS  en Javascript

### QU'EST CE QU'UN OBJET ?

Un objet est un ensemble de propriétés et une propriété est une association entre un nom (aussi appelé clé) et une valeur. La valeur d'une propriété peut être une fonction, auquel cas la propriété peut être appelée « méthode ».

### A QUOI RESSEMBLE UN OBJET ?

Un objet contient une ou plusieurs **propriétés** et / ou **méthodes** (fonctions) entre **{}** :

```
const user = {
id: "1",
firstName: "John",
lastName: "Doe",
age: 35,
email: "john.doe@gmail.com"
}
```
Ici on a un objet simple qui représente un user et qui a 5 propriétés (id, firstName, lastName, age, email) qui ont chacune une valeur. Chaque paire de clé / valeur est séparée par une virgule. Le nom des propriétés n'a pas besoin d'être entouré de **""** mais si vous en utilisez ça ne provoquera pas d'erreur :wink: 

:warning: le nom de l'objet et de ses propriétés est **sensible à la casse** (minuscules / majuscules)

### COMMENT DÉFINIR UN OBJET ?

#### LES INITIALISATEURS D'OBJETS

C'est cette méthode qui a été utilisée pour l'exemple **user** : on crée une variable et on y stocke un objet contenant des propriétés et / ou des méthodes :

```
const user = {
id: "1",
firstName: "John",
lastName: "Doe",
age: 35,
email: "john.doe@gmail.com"
}
```

#### LES CONSTRUCTEURS D'OBJETS

Un constructeur est une fonction qui décrit un objet (ses propriétés et méthodes) et qui va permettre une fois invoquée de créer autant d'objets (**instances**) que nécessaire en lui passant à chaque fois des valeurs différentes :

```
// déclaration de la fonction constructeur
// par convention, le nom des constructeurs d'objets commence par une **majuscule** pour les différencier d'autres types de fonctions

function User(id, firstName, lastName, age, email) {
this.id = id;
this.firstName = firstName;
this.lastName = lastName;
this.age = age;
this.email = email;
}

// création d'objets (instances) grâce au constructeur
// pour créer un nouvel objet, on utilise le mot clé **new**

const user1 = new User("John", "Doe", 35, "john.doe@gmail.com);
const user2 = new User("Bob", "Smith", 29, "bob.smith@gmail.com);
```
:warning: attention à l'ordre des valeurs que vous passez lors de la création d'un objet. Les valeurs doivent être passées dans le même ordre que celui des propriétés dans le constructeur

#### CRÉER UNE NOUVELLE INSTANCE DE LA CLASSE **Object**

On peut aussi créer une nouvelle instance de la classe **Object** :

```
const newUser = new Object(); // on crée un nouvel objet vide
newUser.name = "Bob Smith" // on lui ajoute une nouvelle propriété **name** qui a la valeur **Bob Smith**
```

### ACCÉDER AUX PROPRIÉTÉS D'UN OBJET

On peut utiliser 2 notations pour accéder aux propriétés d'un objet :

- `objectName.objectProperty // utilisation du **.** pour afficher la valeur de la propriété objectProperty`
- `objectName['objectProperty'] // utilisation des **[]**`

:warning: si le nom d'une propriété contient un tiret, un espace ou débute par un chiffre, la notation **[]** est obligatoire

### MODIFIER LA VALEUR D'UNE PROPRIÉTÉ

En fonction de la notation utilisée, on utilise simplement l'opérateur d'affectation **=** :

- `user.firstName = "Brad" // ou`
- `user["firstName"] = "Brad`

### AJOUTER DES PROPRIÉTÉS A UN OBJET

On peut aussi créer une nouvelle propriété pour un objet existant et lui affecter une valeur :

- `user.company = "Google" // ou`
- `user["company"] = "Google`

### BOUCLER SUR LES PROPRIÉTÉS ET VALEURS D'UN OBJET

- boucle `for ... in` :

```
for(property in user1) {
console.log("Le nom de la propriété est " + property};
}
```
Ressource sur l'utilisation de for ... in : [https://developer.mozilla.org/fr/docs/Web/JavaScript/Reference/Instructions/for...in](https://developer.mozilla.org/fr/docs/Web/JavaScript/Reference/Instructions/for...in)

On peut aussi afficher les noms et valeurs des propriétés :

```
for(property in user1) {
console.log("Le nom de la propriété est " + property + " et sa valeur est " + user1[property]};
// ici on utilise la notation **[]** pour accéder à la valeur de chaque propriété
}
```

- méthodes de la classe **Object**

```
const properties = Object.keys(user1);
console.log(properties) // affichera en console un tableau contenant la liste des propriétés de l'objet

const values = Object.values(user1) // même chose mais pour les valeurs

const data = Object.entries(user1) // affichera un tableau de tableaux contenant chacun la paire **clé** / **valeur** (l'équivalent d'un tableau associatif en PHP)
```

Ressources : 

- Mieux comprendre les objets en JS [en] : [https://www.digitalocean.com/community/tutorials/understanding-objects-in-javascript](https://www.digitalocean.com/community/tutorials/understanding-objects-in-javascript)
- Comment utiliser les méthodes de la classe **Object** [en] : [https://www.digitalocean.com/community/tutorials/how-to-use-object-methods-in-javascript](https://www.digitalocean.com/community/tutorials/how-to-use-object-methods-in-javascript)

### PROJET : SELECTION ALEATOIRE D'UN USER DANS UN TABLEAU D'OBJETS AU CLIC SUR UN BOUTON

# Enjoy