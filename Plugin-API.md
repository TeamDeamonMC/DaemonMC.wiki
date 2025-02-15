# Plugin API
This page includes all API methods supported by DaemonMC.
## Player
### Teleport
```player.Teleport(new Vector3(10, -20, 15));```
### Send message
```player.SendMessage("This will appear in player's chat");```
## Server
### GetPlayer(EntityID)
```Server.GetPlayer(123);```
### GetWorld(String);
```Server.GetWorld("My World");```