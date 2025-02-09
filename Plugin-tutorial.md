# First plugin
This tutorial will show you how to create first plugin for DaemonMC.
## Setting up Visual studio.
1. Download .zip source code.
2. Create empty C# Net8 Class project.
3. Add DaemonMC to your project (Right click on "Solution" in "Solution Explorer", Add, Existing project and open DaemonMC project file)
4. Add DaemonMC reference to your project (Right click on your project in "Solution Explorer", add project reference, check DaemonMC and OK)
Now you should be able to use DaemonMC plugin API.
This is simple example plugin showing plugin OnLoad, OnUnload and OnPlayerJoin events:
```
using DaemonMC;
using DaemonMC.Plugin.Plugin;

namespace testPlugin
{
    public class test : Plugin
    {
        public void OnLoad()
        {
            Console.WriteLine("Test Plugin loaded!");
        }

        public void OnUnload()
        {
            Console.WriteLine("Test Plugin unloaded!");
        }

        public void OnPlayerJoin(Player player)
        {
            Console.WriteLine($"Player {player.Username} joined");
        }
    }
}
```