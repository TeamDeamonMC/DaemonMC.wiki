# World
Data sent using there methods is broadcasted to all players in specified World.

## ClearTitle()
Clear all on-screen titles and popups.

```world.ClearTitle()```

## GetBiome(int, int, int)
todo

## GetDimension(Dimension)
Get `World` object of another dimension of the world.
```World netherDimension = world.GetDimension(Dimension.Nether)```

## RefreshChunks()
todo

## RefreshChunk(int, int)
todo

## Send(Packet)
Send custom data packet to all players in this World.
```
SetActorData setActorData = new SetActorData
{
   EntityId = 22,
   Metadata = new Dictionary<ActorData, Metadata>() { { ActorData.VISIBLE_MOB_EFFECTS, new Metadata(1) } }
};
world.Send(setActorData);
```

## SendActionBarTitle(String, int(optional), int(optional), int(optional))
Send action bar messsage.

```world.SendActionBarTitle("hi hi text message");```


## SendBlock(Block, int, int, int)
Send block update to all players in this World using block coordinate system.

```world.SendBlock(new DiamondBlock(), 10, 5, 2);```

## SendBlock(Block, Vector3)
Send block update to all players in this World using player position coordinate system.

```world.SendBlock(new DiamondBlock(), player.Position);```

## SendChatMessage(string, string)
Send chat message from specific source.

```world.SendChatMessage("hi hi text message", "Bot1")```

![chatmessage](https://github.com/user-attachments/assets/cc5a7fa2-83af-42ae-99f4-4bbe0e2da09e)

## SetChunkBiome(int, int, Biome)
todo

## SendJukeboxPopup(String)
Send jukebox like message popup.

``` world.SendJukeboxPopup("hi hi text message");```

![jukeboxpopup](https://github.com/user-attachments/assets/2df46bae-803c-434f-96cb-0717091ccbcd)

## SendLevelEvent(Vector3, LevelEvents, int(optional))
Send [LevelEvent](https://github.com/TeamDeamonMC/DaemonMC/blob/main/DaemonMC/Network/Enumerations/LevelEvent.cs) to all players in this World.

```world.SendLevelEvent(new Vector3(x, y, z), LevelEvents.ParticlesEvaporate);```

## SendMessage(String)
Send chat message.

```world.SendMessage("hi hi text message");```

![message](https://github.com/user-attachments/assets/366af524-8062-40a6-a976-4f287629ffbd)

## SendPopup(String)
Send tooltip like message popup.

```world.SendPopup("hi hi text message");```

![popup](https://github.com/user-attachments/assets/9e23ccac-7b5c-4686-8710-039c0a076ef4)

## SendTitle(String, String(optional), int(optional), int(optional), int(optional))
Send title and subtitle messages.

```world.SendTitle("hi hi text message", "more text");```

![title](https://github.com/user-attachments/assets/12b529e1-dddc-45cb-8afd-a9a0dd9814eb)


## SendTip(String)
Send tooltip message.

```world.SendTip("hi hi text message");```

![tip](https://github.com/user-attachments/assets/fceaadae-7a8e-4eb7-a5b9-7777f3f815f9)

## SetBiome(int, int, int, Biome)
todo

## SetBlock(Block, int, int, int, bool(optional))
Place real block in specified world using block coordinates system. Bool let's disable sending block updates. Setting bool to false is recomended for creating large structures so it won't overload networking.
If bool is set to false you will need to resend chunks to players right after `SetBlock`.

```world.SetBlock(new DiamondBlock(), 10, 5, 2);```

## SetBlock(Block, Vector3, bool(optional))
Place real block in specified world from player position. Usage is same as [SetBlock(Block, int, int, int, bool(optional))](https://github.com/TeamDeamonMC/DaemonMC/wiki/Plugin-API-(Methods)#setblockblock-int-int-int-booloptional)
