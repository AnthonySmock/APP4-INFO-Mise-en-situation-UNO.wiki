# Welcome to the APP4-INFO-Mise-en-situation-UNO wiki!

## API

L'envoie et la réception de données se fait au format json. S'il n'y apas de mention, tous les champs sont requis.

***

### Inscription d'un utilisateur:

**POST /api/subscribe**  

REQUETE:  
Corps:  

     {
        "username" : "userNameOfThePlayer",  
        "password" : "passwordOfThePlayer"  
     }

SUCCES:  
Code: 200  
Corps :  

     {  
        "pid" : pidOfThePlayer
     }

ECHEC:  
Code: 500  
Corps:  

     {
        "info" : "furtherInformation"  
     }  

***

### Connexion de l'utilisateur

**POST /api/connection**  

REQUETE:  
Corps:  

     {
        "username" : "userNameOfThePlayer",  
        "password" : "passwordOfThePlayer"  
     }

SUCCES:  
Code: 200  
Corps :  

     {  
        "pid" : pidOfThePlayer  
     }

ECHEC:  
Code: 500  
Corps:  

     {
        "info" : "furtherInformation"
     }  

***

### Afficher la liste des parties disponibles

**GET /api/game**  

SUCCES:  
Code: 200  
Corps :  

     [  
       {  
         "gid" : gidOfTheGame,   
         "gameName" : "nameOfTheGame",  
         "playerWaiting" : n,  
         PLANNED "maxPlayer" : 4,  
         "isPasswordSet" : true/false, 
      } 
      {  
         "gid" : gidOfTheGame,  
         "gameName" : "nameOfTheGame",  
         "playerWaiting" : n,  
         PLANNED "maxPlayer" : 4,  
         "isPasswordSet" : true/false,  
      }  
      ...  
     ]  

SUCCES:  
Code: 200

ECHEC:  
Code: 500  
Corps:  

     {  
        "info" : "furtherInformation"  
     }  

***

### Créer une partie

**POST /api/game**  

REQUETE:  
Corps:  

    {
       "pid" : pidOfthePlayerCreatingTheGame,  
       "gameName" : "nameOfTheGame",  
       OPTIONAL "gamePassword" : "passwordOfTheGame"  
       PLANNED "maxPlayer" : 4  
    }  

SUCCES:  
Code: 200

ECHEC:  
Code: 500  
Corps:  

     {  
        "info" : "furtherInformation"  
     } 

***

### Entrer dans une partie

**POST /api/play** 

REQUETE:  
Corps:  

***

### Récupérer l'état de la partie courante

**POST /api/state**  

REQUETE:  
Corps:  

***

### Effectuer une action dans la partie courante

**POST /api/action**  

REQUETE:  
Corps:  

## Base de données v0.1

Schéma Player(INTEGER Pid, VARCHAR username, VARCHAR password, INTEGER NbPlayedGames, INTEGER NbWonGames, )

Schéma Game(INTEGER Gid, Pid Creator, Enum State, Pid Winner, INTEGER MaxPlayer, VARCHAR GamePassword, VARCHAR Name)

Schéma PlayerInGame(Pid, Gid)