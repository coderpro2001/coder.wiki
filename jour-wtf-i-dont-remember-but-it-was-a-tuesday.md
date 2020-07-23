# Jour ???

## Petit retour sur l'upload d'image Laravel

### Objectif

Permettre à l'utilisateur connecté d'uploader une image de profil (avatar) et de l'afficher dans une vue

### Steps (selon ma logique perso ;) )

1. créer un lien symbolique (symlink) entre le dossier `storage` de l'application et le dossier `public`.

Le dossier `public` contient toutes les ressources (css, js, images, sons, ...) qui sont nécessaires au bon fonctionnement de votre application et auxquelles le navigateur doit avoir accès. C'est le seul dossier qui sera accessible par votre front.

Le dossier `storage` est un espace de stockage (comme un disque dur) au sein de votre application. Il n'est pas accessible directement par le front. Vous pouvez y stocker diverses ressources dont votre application pourrait avoir besoin en interne.

Le lien symbolique (symlink) va permettre de synchroniser les 2 dossiers et donc de rendre accessibles par le front des ressources qui normalement ne le seraient pas.

Pour créer ce lien, Laravel fournit une commande spécialement prévue pour ça : `php artisan storage:link`

Cette commande créera dans `public` un dossier `storage` qui sera synchronisé avec `storage/app/public`

2. mettre à jour le formulaire d'édition du profil de l'utilisateur

Pour permettre à l'utilisateur d'uploader une image, il faut ajouter un input de type `file` au formulaire dans la vue et lui donner un `name`. Dans notre projet on l'a appelé `avatar`

On doit aussi ajouter un attribut `enctype` dans le tag `<form>` et lui donner la valeur `multipart/form-data` afin de lui permettre de traiter l'envoi de fichiers.
**Attention votre upload ne fonctionnera pas si vous l'oubliez**

3. mettre à jour le modèle `User`

Il faut maintenant mettre à jour le modèle `User` et ajouter le nom de la nouvelle colonne qui sera créée dans la table `users` de la BDD à la propriété `$fillable`.

Dans notre cas, on ajoute `avatar`

```PHP
protected $fillable = [
        'name', 'email', 'password', 'avatar'
    ];
```

4. créer la migration correspondante

Il faut maintenant créer une migration pour ajouter une nouvelle colonne `avatar` dans la table `users`.

`php artisan make:migration add_user_avatar --table=users`

- `add_user_avatar` sera le nom du fichier de migration
- `--table=users` est un argument optionnel qui permettra d'ajouter la colonne à la table `users` sans effacer les données déjà enregistrées

5. modifier le fichier de migration et exécuter le script

Dans la méthode `up` du fichier de migration, il faut ajouter le nom de la colonne et indiquer quel type de valeur elle doit contenir.

Le nom de la colonne sera `avatar` et on va y stocker le chemin vers l'avatar de l'utilisateur, donc une chaîne de caratères. Comme l'utilisateur n'est pas obligé d'uploader une image (dans notre projet en tout cas), on indique que cette colonne peut être nulle.

`$table->string('avatar)->nullable();`

On peut maintenant exécuter le script :

`php artisan migrate`

Si tout est ok la BDD a été mise à jour et les enregistrements existants sont conservés.

6. validation des données

Dans `UsersController.php` il faut maintenant moifier le schéma de validation. Pour l'instant on ne valide que les champs `name` et `email` du formulaire. On doit aussi ajouter `avatar`.

On va fixer quelques contraintes spécifiques :

- le champ `avatar` est optionnel
- le fichier ne peut pas dépasser une certaine taille
- on ne veut que certains types de fichiers images

```PHP
$validatedData = $request->validate([
            'name' => 'required',
            'email' => 'required',
            // ici on met met en place les contraintes d'upload de fichier (taille maxi 2Mb, images uniquement...)
            'avatar' => 'sometimes|max:2000|mimetypes:image/jpg,image/jpeg,image/png,image/svg',
        ]);
```

7. traitement du fichier

Etant donné que l'utilisateur n'est pas obligé d'uploader un avatar, il se peut que le champ `avatar` ne soit pas reçu dans la `$request`. Avant d'aller plus loin, on doit vérifier sa présence :

```PHP
        if ($request->hasFile('avatar')) {
            // code goes here
        }

```

On vérifie ensuite si le fichier est valide :

```PHP
        if ($request->hasFile('avatar')) {
            if ($validatedData['avatar']) {
                // code goes here
            }

        }

```

Si le fichier est valide, on peut le sauvegarger dans notre `storage`. Pour éviter des confilts de nom, on va ajouter un identifiant unique au nom du fichier uploadé. Il y a plusieurs méthodes pour faire ça mais pour notre projet on utilisera un timestamp qui suffira.
Si on fait un `dd($request->files);` on peut voir que le nom du fichier est stocké dans la propriété `originalName`. Pour le récupérer, on doit utiliser un `getter`, la méthode `getClientOriginalName()` :

```PHP
        if ($request->hasFile('avatar')) {
            if ($validatedData['avatar']) {
                $filename = time().'-'.$validatedData['avatar']->getClientOriginalName();

            }

        }

```

8. sauvegarde locale du fichier puis insertion en BDD

On peut maintenant sauvegarder le fichier dans notre storage.
On va utiliser la méthode `storeAs()` qui va permettre de spécifier un dossier de destination, un nom de fichier et sur quel espace de stockage on va le sauvegarder (on peut voir cet espace comme un disque virtuel).

On trouve la liste de ces espaces dans le fichier `config/filesystems.php`. Celui qui nous intéresse est `public` car c'est celui qu'on a synchronisé au tout début.

La méthode `storeAs()` retourne un chemin qu'on va stocker dans une variable. C'est ce chemin qu'on va stocker en BDD :

```PHP
        if ($request->hasFile('avatar')) {
            if ($validatedData['avatar']) {

                $filename = time().'-'.$validatedData['avatar']->getClientOriginalName();

                $path = $validatedData['avatar']->storeAs('avatars', $filename, 'public');

                $user->avatar = $path;
            }
        }
```

On peut maintenant mettre à jour notre utilisateur :

```PHP
$user->update();
```

9. remplacement de l'avatar de l'utilisateur dans le storage

Si l'utilisateur connecté a déjà un avatar, on veut le remplacer pour éviter de sauvegarder des images inutiles :

```PHP
        if ($request->hasFile('avatar')) {
            if ($validatedData['avatar']) {

                $filename = time().'-'.$validatedData['avatar']->getClientOriginalName();

                if (Auth::user()->avatar) {
                    Storage::disk('public')->delete(Auth::user()->avatar);
                }

                $path = $validatedData['avatar']->storeAs('avatars', $filename, 'public');

                $user->avatar = $path;
            }
        }
```

`Storage` est une `façade` en PHP. C'est un `design pattern` qui permet de fournir une interface simple (qui ressemble à une `classe statique`) pour effectuer des opérations sur des classes complexes.

Dans notre cas, on spécifie qu'on travaille sur le disque (espace de stockage) `public` et qu'on va effacer le fichier correspondant à l'utilisateur connecté.

**Attention : on efface au niveau des fichiers et pas en BDD**

10. affichage de l'avatar dans la vue

Dans le template blade de base `app.blade.php` on peut maintenant ajouter une image qui aura comme source le fichier qu'on vient de sauvegarder.

Dans blade, la méthode `asset()` permet d'accéder aux assets dans le dossier `public` :

```PHP
<img src="{{ asset('/storage/' . Auth::user()->avatar) }}" alt="{{Auth::user()->name}}">

```

Dans notre cas, l'image est sauvegardée dans `public/storage/avatars/nom_du_fichier`.

En BDD on a sauvegardé le chemin au format `avatars/nom_du_fichier` donc il suffit d'y ajouter `/storage/`

### Bonus

1. on peut rendre l'affichage de l'avatar conditionnel avec un directive blade :

```BLADE
@if
 {{-- code goes here --}}
@endif
```

2. si l'utilisateur n'uploade pas d'avatar, on peut lui en attribuer un par défaut

### Wrapping Up

Vous avez maintenant les briques essentielles pour mettre en place un système d'upload de fichier sur vos projets

# \#HaveFun \#HopeThatHelps
