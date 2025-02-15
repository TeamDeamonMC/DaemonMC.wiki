# Plugin API
This page includes all API methods supported by DaemonMC.
## Entity
Entity spawn example.

```
var entity = new Spider();
entity.Position = Vector3(0, 0, 0);
entity.Spawn(world);
```
### Spawn(World)
Spawns entity in specified world.

```Spawn(world);```

### Despawn()
Despawns entity.

```Despawn();```

## Player
### Teleport(Vector3)
Teleport player to specified location.

```player.Teleport(new Vector3(10, -20, 15));```
### SendMessage(String)
Send chat message to specified player.

```player.SendMessage("This will appear in player's chat");```
## Server
### GetPlayer(EntityID)
Get Player object using EntityID;

```Server.GetPlayer(123);```
### GetWorld(String);
Get World object using World name

```Server.GetWorld("My World");```

### GetOnlinePlayers()
Get array of Player objects currently on the server.

```Player[] onlinePlayers = Server.GetOnlinePlayers();```