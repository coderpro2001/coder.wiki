# Jour 72 

## Les liens : 
LiveShare : https://prod.liveshare.vsengsaas.visualstudio.com/join?29AA06BAEF3D580E8AA7F7C415FF6BDB59C6

Zoom : https://us02web.zoom.us/j/86825559987?pwd=bDJEdTdlNHVmMnJZeFNCUjRQN1NlUT09

## Le planning : 
    - 9h30 -10h30 (en fait c'est 10h - 10h30 ) : rappel sur la suite des projets
    - 10h30 - 11h00 : toutes vos questions sur les notions abordées hier
    - 11h15 - 12h30 : Un peu de PHP : la correction du brief, suite 
    - 13h30 - 15h30 / 15h45 - 16h30 : projet (rdv inclut)
    - 16h30 - 17h30 : opquast

### Base de données 
#### Les contraintes
Servent à assurer l'intégrité des données dans la base, même si le code PHP et les formulaires sont sensés empêcher ces erreurs. 
Les contraintes sont les suivantes : 
  - UNIQUE : la valeur ne peut apparaître qu'une seule fois dans la table, 
  - PRIMARY KEY : la valeur sert à identifier de manière unique une ligne de la table. Elle est par défaut NOT NULL et UNIQUE 
  - NOT NULL : la valeur ne peut peut être NULL
  - FOREIGN KEY : la valeur doit exister dans la table que la clé étrangère référence; 
  - CHECK : permet de mettre des contraintes "calculées". Par exemple, vérfier qu'un âge est supérieur à 18 ou encore qu'une date d'embauche est supérieure à la date de naissance de la personne embauchée. 

### Les jointures : 
Les jointures servent à lier les tables entre elles. 

Exercice : 
À partir de la base de compétences réalisée hier, créer la requête qui permet d'afficher le nom d'un utilisateur, ses compétences avec leur libellé, et le niveau de la compétence avec le libellé. 

On peut mettre plusieurs tables dans une clause FROM  : 
```sql
SELECT ...
FROM utilisateur, competence, niveau
WHERE ...
```

Si on a besion d'utiliser une colonne qui a le même nom dans plusieurs tables, on doit préfixer par le nom de la table  :
```sql
SELECT utilisateur.id_utilisateur, ...
FROM utilisateur, competence, niveau, niveau_utilisateur
WHERE utilisateur.id_utilisateur = ....
```


La solution (une des solutions) : 
```sql
SELECT utilisateur.username, competence.libelle_competence, niveau.libelle_niveau
FROM utilisateur, competence, niveau, niveau_utilisateur
WHERE 
utilisateur.id_utilisateur = niveau_utilisateur.id_utilisateur 
AND competence.id_competence = niveau_utilisateur.id_competence 
AND niveau.id_niveau = niveau_utilisateur.id_niveau
```

Une autre solution avec une jointure explicite (avec le mot clé JOIN sans WHERE)

```sql
SELECT utilisateur.username, competence.libelle_competence, niveau.libelle_niveau
FROM  niveau_utilisateur JOIN utilisateur ON utilisateur.id_utilisateur = niveau_utilisateur.id_utilisateur JOIN competence ON niveau_utilisateur.id_competence = competence.id_competence JOIN niveau ON
niveau_utilisateur.id_niveau = niveau.id_niveau
```

Avec une jointure naturelle :

```sql
SELECT utilisateur.username, competence.libelle_competence, niveau.libelle_niveau
FROM  niveau_utilisateur 
  NATURAL INNER JOIN utilisateur 
  NATURAL INNER JOIN competence 
  NATURAL INNER JOIN niveau ;
```

Utilisation d'alias (AS)

```sql
SELECT u.username AS nom, c.libelle_competence AS cpt, n.libelle_niveau AS level
FROM  niveau_utilisateur AS nv JOIN utilisateur AS u ON u.id_utilisateur = nv.id_utilisateur JOIN competence AS c ON nv.id_competence = c.id_competence JOIN niveau AS n ON
nv.id_niveau = n.id_niveau
```

