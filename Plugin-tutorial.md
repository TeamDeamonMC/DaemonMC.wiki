# First plugin
This tutorial will show you how to create first plugin for DaemonMC.
## Setting up Visual studio.
1. Create empty C# Net8 Class project.
2. Add DaemonMC NuGet package to your project (Tools -> NuGet Package Manager -> Manage NuGet Packages for Solution, search DaemonMC, choose checkbox Include prerelease, install).
Now you should be able to use DaemonMC plugin API.

## Example plugin.
This is simple example plugin showing plugin OnLoad, OnUnload and OnPlayerJoin events:
```
using DaemonMC;
using DaemonMC.Plugin;

namespace testPlugin
{
    [PluginInfo("TestPlugin", "1.0.0")]
    public class test : Plugin
    {
        public override void OnLoad()
        {
            Console.WriteLine("Test Plugin loaded!");
        }

        public override void OnUnload()
        {
            Console.WriteLine("Test Plugin unloaded!");
        }

        public override void OnPlayerJoined(PlayerJoinedEvent ev)
        {
            Console.WriteLine($"Player {ev.GetPlayer().Username} joined");
        }
    }
}
```

Now you can continue building plugin using Plugin API [Methods](https://github.com/TeamDeamonMC/DaemonMC/wiki/Plugin-API-(Methods)) and [Events](https://github.com/TeamDeamonMC/DaemonMC/wiki/Plugin-API-(Events)).

## Using plugins.
Now you can export your plugin as dll file and put in DaemonMC plugin folder that is usually called "Plugins" and located in same folder as software.

Plugin count and names doesn't matter. Software will look for all .dll files in plugin folder.