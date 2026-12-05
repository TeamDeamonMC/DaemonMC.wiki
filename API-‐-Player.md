# Player
## AddEffect(Effect, int(optional), bool(optional)))
Apply effect to player. First variable is ```Effect``` All possible effect values can be found here [Effects.cs](https://github.com/TeamDeamonMC/DaemonMC/blob/main/DaemonMC/Network/Enumerations/Effects.cs), second variable is optional effect duration in ticks variable. Default value is ```-1``` that will apply for infinite time, last variable is bool that to show or hide effect particles. ```true``` to show particles, ```false``` to hide. Default value is ```true```
This example will apply Fire Resistance effect for 200 ticks or 10 seconds. Player can have multiple different effects at the same time.

```player.AddEffect(Effects.FireResistance, 200)```

## ChangeDimension(Dimension, Vector3(optional))
Transfer player to another dimension of the World.

```player.ChangeDimension(Dimension.Nether, new Vector3(0, 10, 0))```

## ChangeWorld(World, Vector3(optional))
Transfer player to another World.

```player.ChangeWorld("SkyWars", new Vector3(0, 40, 0)) //"SkyWars" is world name for world found in worlds folder "SkyWars.mcworld"```

**Tip:** If you need to switch from one world to another dimension of another world you can do simply use -   [GetDimension(Dimension)](https://github.com/TeamDeamonMC/DaemonMC/wiki/API-%E2%80%90-World#getdimensiondimension) like this:
`Player.ChangeWorld(world.GetDimension(Dimension.Nether));`  where `world` is target world.

## ClearMapDecorations(long)
Remove all map decorations that were added using [SetMapDecorations(long, IEnumerable decorations, IEnumerable (optional))](https://github.com/TeamDeamonMC/DaemonMC/wiki/API-%E2%80%90-Player#setmapdecorationslong-ienumerable-decorations-ienumerable-optional)

`long` value is map id.

## ClearTitle()
Clear all on-screen titles and popups.

```player.ClearTitle()```

## HideBossBar()

Destroy and hide bossbar that was created using [ShowBossBar(string, float, float (optional))](https://github.com/TeamDeamonMC/DaemonMC/wiki/Plugin-API-(Methods)#showbossbarstring-float-float-optional).

```player.HideBossBar()```

In case if you just want to update bossbar values you don't need to use [ShowBossBar()](https://github.com/TeamDeamonMC/DaemonMC/wiki/Plugin-API-(Methods)#showbossbar). Instead you can use these methods:

[SetBossBarColor(BossBarColor)](https://github.com/TeamDeamonMC/DaemonMC/wiki/Plugin-API-(Methods)#setbossbarcolorbossbarcolor) - to update bossbar color

[SetBossBarTitle(string)](https://github.com/TeamDeamonMC/DaemonMC/wiki/Plugin-API-(Methods)#setbossbartitlestring) - to update bossbar title

[SetBossBarValue(float)](https://github.com/TeamDeamonMC/DaemonMC/wiki/Plugin-API-(Methods)#setbossbarvaluefloat) - to update bossbar value

## Kick(String)
Disconnect player from the server with message.

```player.Kick("You have been kicked");```

## MoveTo(Vector3)
Move player to specified location. (For longer distances use [Teleport(Vector3)](https://github.com/TeamDeamonMC/DaemonMC/wiki/Plugin-API-(Methods)#teleportvector3))

```player.MoveTo(new Vector3(10, -20, 15))```

## PlayAnimation(string, bool(optional))
Broadcast (Bool - true) or send to only player itself (Bool - false) animation registered by ResourcePackManager [RegisterAnimation](https://github.com/TeamDeamonMC/DaemonMC/wiki/Plugin-API-(Methods)#registeranimationstring-string-string-stringoptional).

```player.PlayAnimation("CustomSpawnAnimation")```

## RemoveMapData(long)
Wipe map data that was set using [SetMapData(long, Image)](https://github.com/TeamDeamonMC/DaemonMC/wiki/API-%E2%80%90-Player#setmapdatalong-image).

## ResendChunks()
todo

## ResendChunk(int, int)
todo

## RemoveEffect(Effect)
Remove effect from player that have been added using [AddEffect(Effect, int(optional), bool(optional)))](https://github.com/TeamDeamonMC/DaemonMC/wiki/Plugin-API-(Methods)#addeffecteffect-intoptional-booloptional) and it's duration is not ended.

## Send(Packet)
Send custom data packet.
```
SetActorData setActorData = new SetActorData
{
   EntityId = 22,
   Metadata = new Dictionary<ActorData, Metadata>() { { ActorData.VISIBLE_MOB_EFFECTS, new Metadata(1) } }
};
player.Send(setActorData);
```

## SendAbilities(byte, byte)
Change player permission levels.

```player.SendAbilities(3, 0) //playerPermissions, commandPermissions```

## SendChatMessage(string, string)
Send chat message from specific source.

```player.SendChatMessage("hi hi text message", "Bot1")```

![chatmessage](https://github.com/user-attachments/assets/cc5a7fa2-83af-42ae-99f4-4bbe0e2da09e)

## SendActionBarTitle(String, int(optional), int(optional), int(optional))
Send action bar messsage.

```player.SendActionBarTitle("hi hi text message");```

![actionbar](https://github.com/user-attachments/assets/b4bb98d0-b208-4d82-a895-15bd1d295565)

## SendJukeboxPopup(String)
Send jukebox like message popup.

``` player.SendJukeboxPopup("hi hi text message");```

![jukeboxpopup](https://github.com/user-attachments/assets/2df46bae-803c-434f-96cb-0717091ccbcd)

## SendLevelEvent(Vector3, LevelEvents, int(optional))
Send [LevelEvent](https://github.com/TeamDeamonMC/DaemonMC/blob/main/DaemonMC/Network/Enumerations/LevelEvent.cs) to specified player.

```player.SendLevelEvent(new Vector3(10, -50, 20), LevelEvents.ParticlesEvaporate);```

## SendMetadata(Bool)
Send to player itself (Bool - false) or broadcast (Bool - true) to every player this player updated metadata values.

```player.SendMetadata(true);```

## SendMessage(String)
Send chat message to specified player.

```player.SendMessage("hi hi text message");```

![message](https://github.com/user-attachments/assets/366af524-8062-40a6-a976-4f287629ffbd)

## SendPopup(String)
Send tooltip like message popup.

```player.SendPopup("hi hi text message");```

![popup](https://github.com/user-attachments/assets/9e23ccac-7b5c-4686-8710-039c0a076ef4)

## SendTip(String)
Send tooltip message.

```player.SendTip("hi hi text message");```

![tip](https://github.com/user-attachments/assets/fceaadae-7a8e-4eb7-a5b9-7777f3f815f9)

## SendTitle(String, String(optional), int(optional), int(optional), int(optional))
Send title and subtitle messages.

```player.SendTitle("hi hi text message", "more text");```

![title](https://github.com/user-attachments/assets/12b529e1-dddc-45cb-8afd-a9a0dd9814eb)

## SetBossBarColor(BossBarColor)
Set color of the bossbar. Color values can be found in `BossBarColor` class.

```player.SetBossBarColor(BossBarColor.Yellow);```

Possible BossBarColor values are:
`Pink, Blue, Red, Green, Yellow, Purple, RebeccaPurple, White`

![bossbarcolor](https://github.com/user-attachments/assets/e41b97e1-0a67-47c0-a0a5-c0b5ef3df995)

## SetBossBarTitle(string)
Set title of the bossbar.

```player.SetBossBarTitle("Current streak");```

## SetBossBarValue(float)
Set value of the bossbar how full it should be. Minimum value is 0.0f and max value is 1.0f.

```player.SetBossBarValue(0.4f);```

## SetFlag(ActorFlags, Bool)
Enable (Bool - true) or disable (Bool - false) [ActorFlags](https://github.com/TeamDeamonMC/DaemonMC/blob/main/DaemonMC/Network/Enumerations/ActorFlags.cs) data for the player.

```player.SetFlag(ActorFlags.ONFIRE, true);```

## SetNameTag(string)
Change player display name that other players can see.

```player.SetNameTag($"Mod {player.username}")```

## SetMapData(long, Image<Rgba32>)
Set up map data for specific map using encoded `Image<Rgba32>` map `UUID` that is `long` value.
You will need come up with your own `Image<Rgba32>` impementation here. **Important that image size have to be excatly 128x128.**
Code to generate test gradient `Image<Rgba32>` object using `SixLabors.ImageSharp`:
```
private static Image<Rgba32> DrawGradient()
{
   var image = new Image<Rgba32>(128, 128);
   for (int y = 0; y < 128; y++)
   {
      for (int x = 0; x < 128; x++)
      {
         image[x, y] = new Rgba32((byte)(x * 2), (byte)(y * 2), 160);
      }
   }
   return image;
}
```
If you want to use PNG picture, using `SixLabors.ImageSharp` it's really simple:
```
private const long MapId = 2_000_001;
var image = Image.Load<Rgba32>("myMap.png");
player.SetMapData(MapId, image);
```

**Important:** `MapId` is map identification that have to match `FilledMap` item NBT value. According to code on the top `FilledMap` item have to look like this where `map_uuid` have same value as `MapId` that is `2_000_001`:
```
FilledMap MapItem = new FilledMap() { Data = new NbtCompound { new NbtLong("map_uuid", MapId), new NbtByte("map_display_players", 1) } };
```

**Also don't forget if you will use icons or decorations: `new NbtByte("map_display_players", 1)` Without that map won't show icons**

## SetMapDecorations(long, IEnumerable<MapDecoration> decorations, IEnumerable<MapTrackedObject> (optional))
Decorations are various interesting icons that can be put over and around the map. All possible Decoration values can be found in [MapIcon.cs](https://github.com/TeamDeamonMC/DaemonMC/blob/main/DaemonMC/Network/Enumerations/MapIcon.cs)
Since this function accepts `IEnumerable` we can simply create list to add all icons that we want to put on the map like
```
private static MapDecoration[] FixedIcons =
{
    MapDecoration.AtPixel(MapIcon.Mansion, 10, 24, label: "Mansion"),
    MapDecoration.AtPixel(MapIcon.Monument, 100, 30, label: "Monument"),
    MapDecoration.AtPixel(MapIcon.VillagePlains, 30, 96, label: "Village"),
    MapDecoration.AtPixel(MapIcon.TrialChambers, 96, 100, label: "Trial Chambers"),
    MapDecoration.AtPixel(MapIcon.XWhite, 64, 64, label: "Spawn"),
};
```
And now we can apply them to the map with the same `MapId` with value `2_000_001`
```
player.SetMapDecorations(MapId, FixedIcons, FixedIcons.Select((_, i) => MapTrackedObject.ForBlock(new Vector3(i, 0, 0))));
```

<img width="824" height="651" alt="maps" src="https://github.com/user-attachments/assets/f939f392-4550-4b16-8f74-39bbfc41b440" />

In the same way you can also add players to the map using icons like `MarkerGreen` and update their locations according to player loaction or use builtin functions like [ForPlayer(Player, Vector3, int, MapIcon, string, MapIcon?)](https://github.com/TeamDeamonMC/DaemonMC/blob/main/DaemonMC/Utils/Game/MapDecoration.cs#L41)
```
foreach (var player in Server.GetOnlinePlayers())
{
    if (!IsHoldingMap(player)) continue;

    var world = player.CurrentWorld;
    if (world == null) continue;
			
    var mapCenter = new Vector3(world.SpawnX, 0, world.SpawnZ);
    var arrow = MapDecoration.ForPlayer(player, mapCenter, label: player.Username);
			
    var icons = FixedIcons.Append(arrow);
    var owners = FixedIcons.Select((_, i) => MapTrackedObject.ForBlock(new Vector3(i, 0, 0))).Append(MapTrackedObject.ForEntity(player.EntityID));

    player.SetMapDecorations(MapId, icons, owners);
}
```

## SetPermissions(PermissionSet)
Set custom player permissions using [PermissionSet](https://github.com/TeamDeamonMC/DaemonMC/blob/e36cd5715e9782e6fa41adc1b23315c13beb5d32/DaemonMC/Utils/Game/AbilitiesData.cs#L23) values.

```player.SetPermissions(new PermissionSet() { Build = true, Mine = false, AttackMobs = true });```

## ShowBossBar(string, float, float (optional))
Initialize and show bossbar to the player.
From code below value `10` is telling in how many blocks bossbar should be split. Value `0.3f` is percentage value of the bossbar how full it should be. It's minimum value is always 0.0f and max value is 1.0f.

```player.ShowBossBar("Current streak", 10, 0.3f);```

![bossbar](https://github.com/user-attachments/assets/e019d4e3-8392-4fd7-98dd-2150594842c5)

In case if you just want to update bossbar values you don't need to use [HideBossBar()](https://github.com/TeamDeamonMC/DaemonMC/wiki/Plugin-API-(Methods)#hidebossbar). Instead you can use these methods:

[SetBossBarColor(BossBarColor)](https://github.com/TeamDeamonMC/DaemonMC/wiki/Plugin-API-(Methods)#setbossbarcolorbossbarcolor) - to update bossbar color

[SetBossBarTitle(string)](https://github.com/TeamDeamonMC/DaemonMC/wiki/Plugin-API-(Methods)#setbossbartitlestring) - to update bossbar title

[SetBossBarValue(float)](https://github.com/TeamDeamonMC/DaemonMC/wiki/Plugin-API-(Methods)#setbossbarvaluefloat) - to update bossbar value

## Teleport(Vector3)
Teleport player to specified location.

```player.Teleport(new Vector3(10, -20, 15));```

## Transfer(String, ushort)
Transfter player to other server.

```player.Transfer("mc.cobwebsmp.com", 19132);```
