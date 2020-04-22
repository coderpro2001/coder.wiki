## JOUR 36

## LIENS

    NOUVEAU LIVESHARE

    https://prod.liveshare.vsengsaas.visualstudio.com/join?8FDAD83C3B6CD528C79329F25E889B0782EA

    ZOOM

    https://zoom.us/j/892597697?pwd=Q2tCb0lSQzU1bGEwM0RtYmR6NEk1UT09

## Today

### Projet Todolist

Le concept du projet : créer une appli web qui permet d'afficher les tâches en cours, d'en créer de nouvelles et d'éditer ou supprimer les tâches existantes

### Fonctionnement

Le projet sera organisé sous forme d'API qui sera contactée par un script js via AJAX.

index.php

    -> main.js

        -> contrôleur principal `MainController.php`

            -> contrôleur spécialisé `TodoController.php`

                -> modèle `Model.php`

                    -> Database `Database.php`

                        -> fichier de configuration `config.php`
