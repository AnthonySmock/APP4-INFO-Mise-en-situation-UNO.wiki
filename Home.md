# Welcome to the APP4-INFO-Mise-en-situation-UNO wiki!

## API

L'envoie et la réception de données se fait au format json.

réflexion en cours !


## Base de données v0.1

Schéma Player(INTEGER Pid, VARCHAR username, VARCHAR password, INTEGER NbPlayedGames, INTEGER NbWonGames, )

Schéma Game(INTEGER Gid, Pid Creator, Enum State, Pid Winner, INTEGER MaxPlayer, VARCHAR GamePassword, VARCHAR Name)

Schéma PlayerInGame(Pid, Gid)