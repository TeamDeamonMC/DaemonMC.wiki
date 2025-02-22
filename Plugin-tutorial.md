# First plugin
This tutorial will show you how to create first plugin for DaemonMC.
## Setting up Visual studio.
1. Download .zip source code.
2. Create empty C# Net8 Class project.
3. Add DaemonMC to your project (Right click on "Solution" in "Solution Explorer", Add, Existing project and open DaemonMC project file)
4. Add DaemonMC reference to your project (Right click on your project in "Solution Explorer", add project reference, check DaemonMC and OK)
Now you should be able to use DaemonMC plugin API.

## Example plugin.
This is simple example plugin showing plugin OnLoad, OnUnload and OnPlayerJoin events:
```
using DaemonMC;
using DaemonMC.Plugin.Plugin;

namespace testPlugin
{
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

        public override void OnPlayerJoin(Player player)
        {
            Console.WriteLine($"Player {player.Username} joined");
        }
    }
}
```

Now you can continue building plugin using [Plugin API](https://github.com/laz1444/DaemonMC/wiki/Plugin-API).

## Using plugins.
Now you can export your plugin as dll file and put in DaemonMC plugin folder that is usually called "Plugins" and located in same folder as software.

Plugin count and names doesn't matter. Software will look for all .dll files in plugin folder.