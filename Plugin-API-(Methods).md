# Plugin API (Methods)
This page includes all API methods supported by DaemonMC.
## Entity
Entity spawn example.
All entity variants can be found here [VanillaEntities](https://github.com/laz1444/DaemonMC/tree/main/DaemonMC/Entities/VanillaEntities)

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

## _Events_
Check this page to learn how to use events: [Events](https://github.com/laz1444/DaemonMC/wiki/Plugin-API-(Examples)#events).

## Player
### Kick(String)
Disconnect player from the server with message.

```player.Kick("You have been kicked");```
### Teleport(Vector3)
Teleport player to specified location.

```player.Teleport(new Vector3(10, -20, 15));```
### SetFlag(ActorFlags, Bool)
Enable (Bool - true) or disable (Bool - false) [ActorFlags](https://github.com/laz1444/DaemonMC/blob/main/DaemonMC/Network/Enumerations/ActorFlags.cs) data for the player. **Don't forget to call SendMetadata() after SetFlag(ActorFlags, Bool) to send updated values.**

```player.SetFlag(ActorFlags.ONFIRE, true);```
### SendMetadata(Bool)
Send to player itself (Bool - false) or broadcast (Bool - true) to every player this player updated metadata values.

```player.SendMetadata(true);```
### SendLevelEvent(Vector3, LevelEvents)
Send [LevelEvent](https://github.com/laz1444/DaemonMC/blob/main/DaemonMC/Network/Enumerations/LevelEvent.cs) to specified player.

```player.SendLevelEvent(new Vector3(10, -50, 20), LevelEvents.ParticlesEvaporate);```
### SendMessage(String)
Send chat message to specified player.

```player.SendMessage("This will appear in player's chat");```
## Server
### GetPlayer(EntityID)
Get Player object using EntityID;

```Player player = Server.GetPlayer(123);```
### GetWorld(String);
Get World object using World name

```World world = Server.GetWorld("My World");```

### GetOnlinePlayers()
Get array of Player objects currently on the server.

```Player[] onlinePlayers = Server.GetOnlinePlayers();```