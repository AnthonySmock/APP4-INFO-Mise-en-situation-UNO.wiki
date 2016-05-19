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
Code: 400  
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
Code: 400  
Corps:  

     {
        "info" : "furtherInformation"
     }  

***

### affichage du profil

**POST /api/profil**  

REQUETE:  
Corps:  

     {
        "pid" : "idOfThePlayer"
     }

SUCCES:  
Code: 200  
Corps :  

     {  
        "gameWon" : numberOfGameWon,
        "gamePlayed" : numberOfGamePlayed
     }

ECHEC:  
Code: 400  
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
Code: 400  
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

    {
       "gid" : gid,
       "yourCards" : [  
                      {  
                         "cid" : cid,
                         "color" : "cardColor",  
                         "number" : "cardNumber"
                      }
                      {
                         "cid" : cid,
                         "color" : "cardColor",
                         "number" : "cardNumber"
                      }
                      ...
                     ]
    }

ECHEC:  
Code: 400  
Corps:  

     {  
        "info" : "furtherInformation"  
     } 

***

### Entrer dans une partie

**POST /api/play** 

REQUETE:  
Corps:  

    {
       "pid" : pid,
       "gid" : gid,
       OPTIONAL "password" : "password"
    }
***

### Récupérer l'état de la partie courante

**POST /api/state**  

REQUETE:  
Corps:  

    {
       "pid" : pid,
       "gid" : gid,
    }

SUCCES:
Code: 200   
Corps:  

    {  
       "isYourTurn" : true/false,  
       "isFinished" : true/false,  
       "isWinner" : true/false,  
       "isBegun" : true/false,
       IF EXISTS "upperCard" : {
                        "color" : "color",
                        "number" : "number"
                     }
       "yourCards" : [  
                      {  
                         "cid" : cid,
                         "color" : "cardColor",  
                         "number" : "cardNumber"
                      }
                      {
                         "cid" : cid,
                         "color" : "cardColor",
                         "number" : "cardNumber"
                      }
                      ...
                     ]
       IF EXISTS "othersNumberOfCards" : [
                          {  
                            "username" : "usernameOfTheOtherPlayer",  
                            "numberOfCards" : numberOfCards
                          }
                          {
                            "username" : "usernameOfTheOtherPlayer",
                            "numberOfCards" : numberOfCards
                          }
                          ...
                         ]
    }

ECHEC:  
Code: 400  
Corps:  

    {
       "info" : "info"
    }

***

### Effectuer une action dans la partie courante

**POST /api/action**  

REQUETE:  
Corps:  

    {
       "pid" : pid,
       "gid" : gid,
       "action" : "draw/play"(,)
       IF "action" EQUAL "play"   
       "cid" : cid
       ENDIF
    }

SUCCES:  
Code: 200  
Corps:  

    IF "action" WAS "draw"
    {
       "cid" : cid,
       "color" : "color",  
       "number" : "number"
    }
    ENDIF

ECHEC:  
Code: 400  
Corps:  

    {
       "info" : "info"
    }

## Base de données v0.1

Schéma Player(INTEGER Pid, VARCHAR username, VARCHAR password, INTEGER NbPlayedGames, INTEGER NbWonGames, )

Schéma Game(INTEGER Gid, Pid Creator, Enum State, Pid Winner, INTEGER MaxPlayer, VARCHAR GamePassword, VARCHAR Name)

Schéma PlayerInGame(Pid, Gid)