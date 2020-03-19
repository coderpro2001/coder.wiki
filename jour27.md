## Jour 27

### LIEN LIVESHARE DU JEUDI 19

[https://prod.liveshare.vsengsaas.visualstudio.com/join?30C8C9F25AA5E8AC2F3C61588EC21D2D8565](https://prod.liveshare.vsengsaas.visualstudio.com/join?30C8C9F25AA5E8AC2F3C61588EC21D2D8565)

### LIEN ZOOM

[https://zoom.us/j/253621322?pwd=Lzl0cXhod2NkOVlnYTEvb1R4c1J0UT09](https://zoom.us/j/253621322?pwd=Lzl0cXhod2NkOVlnYTEvb1R4c1J0UT09)

---

### Proverbe du jour

> "Seul un idiot mesure la profondeur de l'eau avec ses deux pieds"

# Ze Pitch

Créer un formulaire d'upload d'images en PHP

## Steps

### Create database

`files`

### Create table in database

Fields :

- id: INT AUTO_INCREMENT NOT NULL PRIMARY KEY
- name: varchar(255)
- path: varchar(255)
- createdAt DATETIME default CURRENT_TIMESTAMP

### Create a folder for your project

### Setup HTML view

We need an `index.php` file and inside it a form to submit a file and save it to the database

The form should use the `POST` method since we are going to write informations in the database.

Since we are going to upload files, we must add an `enctype` property to our form with a value of `"multipart/form-data"`

Ex : `enctype="multipart/form-data"`

> Resource : [Les attributs de formulaires HTML](https://developer.mozilla.org/fr/docs/Web/HTML/Element/Form)

Inside our form, we need at least :

1. an input of type `file`
2. a `submit` button (or input of type submit)

### Create an `uploads` folder where submitted images will be saved at the root of the project

### Create a lib folder that will contain our functions

### Inside the `lib` folder create a file to store our functions

`functions.php`

### At the root of the `lib` folder create a `config.php` file to store our connection credentials

In this file, will define our database credentials as PHP constants :

Ex : `const DSN = "mysql:host=localhost;dbname=nom_table;charset=utf8";`

Remember `PDO` needs (at least) 3 arguments to establish a connection :

1. the DSN
2. the mysql user name
3. the mysql user password

ex : `PDO("mysql:host=localhost;dbname=nom_table;charset=utf8", "root", "root");`

We can pass a 4th argument which is an array of options

Ex :

```

    $options = [
        PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION,
        PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC,
        PDO::ATTR_EMULATE_PREPARES => false,
    ];

    PDO("mysql:host=localhost;dbname=nom_table;charset=utf8", "root", "root", $options);
```

### Inside our `functions.php` file create a function to handle database connection

If everything works fine, our function will establish the connection with the database and `return` a PDO object that we will use to query the database, if not, it will `throw` a `PDOException` and the error message.

For that we will use a `try ... catch` block

It will use our credentials, so we MUST require `config.php` at the top of our `functions.php` file so we can access our constants when needed

### Since we are going to use our `functions.php` file, we need to require it at the top of our `index.php`.

### We need to create another function in `functions.php` to handle the form submission

Our function will take a `request` as parameter and will be in charge of several operations :

1.  receive the submitted informations
2.  perform check on values
3.  format values
4.  connect to database
5.  save informations in database

- Since we are dealing with files, we will use the `$_FILES` superglobal

> Resource : [\$\_FILES superglobal](https://www.php.net/manual/fr/features.file-upload.post-method.php)

The `$_FILES` superglobal stores an associative array with keys :

1.  name
2.  type
3.  tmp_name
4.  errorhttps://www.php.net/manual/fr/features.file-upload.post-method.php
5.  size

- In our function we first have to check if the form was submitted before executing some code

- Then, since we are going to use the values in this array, we can `extract` them to be easily accessible

- We have to check for any `error` before proceeding to the next steps. If we have an error we must prevent form submission

- Next we will check that the mime type is correct and that it matches the file extensions we allow for upload

> [Mime Types](https://developer.mozilla.org/fr/docs/Web/HTTP/Basics_of_HTTP/MIME_types)

- If we have no error, we then need to format our file name and replace any space in with `-` or `_`

We can now proceed to file upload

The file will first be saved to a local directory under a `unique` name to avoid rewriting existing file

- We must create a unique name for the file

> Resource : [The uniqid() function](https://www.php.net/manual/fr/function.uniqid.php)

- We now must specify in which folder images will be saved. In our case it's in the `uploads` folder

- If upload is ok, we can save the informations to the database :

1.  name
2.  path
