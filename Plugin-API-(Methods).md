This page includes all API methods supported by DaemonMC.

Check this page to learn how to use events: [Events](https://github.com/laz1444/DaemonMC/wiki/Plugin-API-(Events)#events)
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

## Player
### Kick(String)
Disconnect player from the server with message.

```player.Kick("You have been kicked");```

### MoveTo(Vector3)
Move player to specified location. (For longer distances use [Teleport(Vector3)](https://github.com/laz1444/DaemonMC/wiki/Plugin-API-(Methods)#teleportvector3))

```player.MoveTo(new Vector3(10, -20, 15))```

### Teleport(Vector3)
Teleport player to specified location.

```player.Teleport(new Vector3(10, -20, 15));```

### SetFlag(ActorFlags, Bool)
Enable (Bool - true) or disable (Bool - false) [ActorFlags](https://github.com/laz1444/DaemonMC/blob/main/DaemonMC/Network/Enumerations/ActorFlags.cs) data for the player. **Don't forget to call SendMetadata() after SetFlag(ActorFlags, Bool) to send updated values.**

```player.SetFlag(ActorFlags.ONFIRE, true);```

### Send(Packet)
Send custom data packet.
```
SetActorData SetActorData = new SetActorData
{
   EntityId = 22,
   Metadata = new Dictionary<ActorData, Metadata>() { { ActorData.VISIBLE_MOB_EFFECTS, new Metadata(1) } }
};
world.Send(SetActorData);
```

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
## World
Data sent using there methods is broadcasted to all players in specified World.

### Send(Packet)
Send custom data packet to all players in this World.
```
SetActorData SetActorData = new SetActorData
{
   EntityId = 22,
   Metadata = new Dictionary<ActorData, Metadata>() { { ActorData.VISIBLE_MOB_EFFECTS, new Metadata(1) } }
};
world.Send(SetActorData);
```

### SendBlock(Block, int, int, int)
Send block update to all players in this World using block coordinate system.

```SendBlock(new DiamondBlock(), 10, 5, 2);```

### SendBlock(Block, Vector3)
Send block update to all players in this World using player position coordinate system.

```SendBlock(new DiamondBlock(), player.Position);```

### SendLevelEvent(Vector3, LevelEvents, int(optional))
Send [LevelEvent](https://github.com/laz1444/DaemonMC/blob/main/DaemonMC/Network/Enumerations/LevelEvent.cs) to all players in this World.

```SendLevelEvent(new Vector3(x, y, z), LevelEvents.ParticlesEvaporate);```



