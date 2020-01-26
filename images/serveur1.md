## Navigateur / Serveur Web 

@startuml
Navigateur   -[#red]->       "Serveur Web"    : REQUETE
"Serveur Web"  -[#0000FF]->    Navigateur     : REPONSE
@enduml

## Front / Back 

@startuml
Front   -[#red]->       Back    : REQUETE
Back    -[#0000FF]->    Front   : REPONSE
@enduml


## Client / Serveur 


@startuml
Client   -[#red]->      Serveur    : REQUETE
Serveur  -[#0000FF]->   Client   : REPONSE
@enduml
