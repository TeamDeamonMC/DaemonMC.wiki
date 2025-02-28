## OnLoad()
This event is called one time at server startup.
```
public override void OnLoad()
{
    Console.WriteLine("Plugin loaded");
}
```

## OnUnload()
This event is called one time at server shutdown.
```
public override void OnUnload()
{
    Console.WriteLine("Plugin loaded");
}
```

## OnPacketReceived(IPEndPoint, Packet)
This event is called when server receive packet. This example is showing how to read what player said from text packet.
```
public override bool OnPacketReceived(IPEndPoint ep, Packet packet)
{
    if (packet is TextMessage textMessage)
    {
        var player = Server.GetPlayer(ep);
        Console.WriteLine($"{player.Username} said {textMessage.Message}");
    }
    Console.WriteLine(packet.Id);
    return true;
}
```
You probably noticed that this is bool instead of void. That's because this is cancellable event.

**true** - means that server should continue handle and process packet internally.

**false** - means that server should ignore received packet.

Example below shows how this can be used to prevent specific player from chatting.
```
public override bool OnPacketReceived(IPEndPoint ep, Packet packet)
{
    if (packet is TextMessage textMessage)
    {
        var player = Server.GetPlayer(ep);
        if(mutedPlayer.Contains(player.XUID)) //Why using XUID instead of Username? Players may change their username but XUID can't, it's like account id.
        {
            player.SendMessage("You are muted and can't chat.");
            return false; //So let's ignore muted player's chat text packet because he is muted.
        }
    }
    return true;
}
```
## OnPacketSent(IPEndPoint, Packet)
This event is called when server sends packet to player. It's working similar like [OnPacketReceived()](https://github.com/laz1444/DaemonMC/wiki/Plugin-API-(Tutorials)#onpacketreceived) but you can work with processed packets by server just before they are going to be sent.

Example bellow is showing how this can be used to add senders username to chat message.
```
        public override bool OnPacketSent(IPEndPoint ep, Packet packet)
        {
            if (packet is TextMessage textMessage)
            {
                textMessage.Message = $"{textMessage.Username} said {textMessage.Message}"; //let's edit TextMessage packet
                 textMessage.Username = "";
            }
            return true;
        }
```

## OnPlayerJoined(Player)
This event is called when player joined the server.
This example is showing how to teleport player to specific location like worlds spawn.
```
public override void OnPlayerJoined(Player player)
{
    player.Teleport(new Vector3(2, -55, -11));
}
```

## OnPlayerLeaved(Player)
This event is called when player leaved the server.
Example shows how to send leave message to online players.
```
public override void OnPlayerLeaved(Player player)
{
    player.CurrentWorld.SendMessage($"{player.Username} Leaved");
}
```

## OnPlayerMove(Player)
This event is called every time when player moves, change head rotation. Example shows how to use this to make auto bridge - place block under player.
```
public override void OnPlayerMove(Player player)
{
    player.SendBlock(new DiamondBlock(), player.Position - new Vector3(0, -3, -0)); //player position - player height
}
```