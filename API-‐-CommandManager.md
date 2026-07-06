# CommandManager
## Register(Command, Action<Player>)
Register new command with function.

```CommandManager.Register(new Command("hub", "Teleport back to hub"), tpHub);```

You will also need to create function for every command that will get called on command use. Example below shows function for "hub" command including trasfering to hub World if player isn't there. 

```
private void tpHub(Player player)
{
    if (player.CurrentWorld.LevelName != "hub")
    {
        player.ChangeWorld(Server.GetWorld("hub"), new Vector3(2, -54, -11));
    }
    else
    {
        player.Teleport(new Vector3(2, -54, -11));
    }
}
```

## Unregister(string)
Unregister built-in or other registered commands that you don't need.

```CommandManager.Unregister("about")```
