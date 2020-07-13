# Planning : 
Full Laravel, toute la journée. 

On va créer les contrôleurs pour les skills et les levels, et voire comment on traite et valide les formulaires. 
La doc : 
Pour les contrôleurs : https://laravel.com/docs/7.x/controllers 
Pour la validation de formulaire : https://laravel.com/docs/7.x/validation

## Pour le debug laravel

On va utiliser un outil nommé DebugBar (qui s'utilise seulement en développement) :
```
composer require barryvdh/laravel-debugbar
```


## Contrôleur pour les compétences (SkillController)
on utilise la commande 
```
php artisan make:controller SkillController --resource --model=Skill
```
`--resource` sert à générer le skelette des 7 fonctions pour le CRUD. 
`--model=Skill` précise que le CRUD s'effectuera sur le modèle Skill

Il faut : 
  - remplir les méthodes du contrôleur (on utilisera les fonctions d'Eloquent : https://laravel.com/docs/7.x/eloquent)
  - créer les formulaires de création et d'édition (template blade)
  - ajouter les routes qui vont bien (fichier routes\web.php)
  
### Création des templates 
L'organisation est la suivante : 
un répertoire avec le nom du model : skill. 
à l'intérieur on créé 4 fichiers : 
 - create.blade.php
 - edit.blade.php
 - show.blade.php
 - index.blade.php

On commence par le template index pour afficher tout simplement la liste de toutes les compétences. 

Puis on implémente la fonction index dans le SkilController (fichier app\Http\controller\SkillController) : 
```php
    public function index()
    {
        $skills = Skill::all();
        return view('skill.index', ['skills' => $skills]);
    }
```

Enfin, on crée la route qui permet d'afficher les compétences, en appellant la méthode `index` du contrôleur `SkillController` : 
```php
Route::get('skills', 'SkillController@index')->name('skills');
```
Au passage, on nomme la route en l'appelant `skills`. On pourra utiliser plus tard cette route nommée. 
Pour vérifier nos routes, on peut utiliser la commande : 
```
php artisan route:list
```