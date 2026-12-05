# DaemonMC Wiki
Here you can find everything related to plugins and more.

# About API

This page includes all plugin API methods supported by DaemonMC.

Other variables and functions that are not mentioned here but also can be called from other sources are not safe and may change in future without warning. Methods below are safe, static, changes in rare cases and usually are backward compatible.

Plugin API in this page is split into classes in alphabetical order similar to software's internal structure.<br>
Below are sorted some API methods that belongs to same system but are scattered across the wiki because of this class structure and alphabetical order.

## Bossbars
![bossbar](https://github.com/user-attachments/assets/31cc2598-d4bc-4563-b914-161edff96315)

Bossbar is bar at the top of the screen that is supposed to track health of the boss mob but in our case it is used for everything that you can imagine and maybe more like streak, friends online, various timers and counters. DaemonMC API provides extremly simple access and manipulations with bossbars. Currently only one bossbar is supported by the player at the same time.

API methods for bossbars are part of [Player](https://github.com/TeamDeamonMC/DaemonMC/wiki/Plugin-API-(Methods)#player) class.

API methods for bossbars:
* [Player.ShowBossBar(string, float, float (optional))](https://github.com/TeamDeamonMC/DaemonMC/wiki/API-%E2%80%90-Player#showbossbarstring-float-float-optional) - To initialize the bossbar.
* [Player.HideBossBar()](https://github.com/TeamDeamonMC/DaemonMC/wiki/API-%E2%80%90-Player#hidebossbar) - To destroy the bossbar
* [Player.SetBossBarTitle(string)](https://github.com/TeamDeamonMC/DaemonMC/wiki/API-%E2%80%90-Player#setbossbartitlestring) - To change bossbar title
* [Player.SetBossBarValue(float)](https://github.com/TeamDeamonMC/DaemonMC/wiki/API-%E2%80%90-Player#setbossbarvaluefloat) - To change bossbar value
* [Player.SetBossBarColor(BossBarColor)](https://github.com/TeamDeamonMC/DaemonMC/wiki/API-%E2%80%90-Player#setbossbarcolorbossbarcolor) - To change bossbar color

## Map
<img width="624" height="451" alt="maps" src="https://github.com/user-attachments/assets/f939f392-4550-4b16-8f74-39bbfc41b440" />

Map is navigation item in vanilla game play but it's something more in DaemonMC. It's highly customisable item that can be used to draw anything using plugin API methods. Supported plugin API methods include:
* [Player.SetMapData(long, Image)](https://github.com/TeamDeamonMC/DaemonMC/wiki/API-%E2%80%90-Player#setmapdatalong-image) -  To set map data using `Image<Rgba32>`
* [Player.SetMapDecorations(long, IEnumerable decorations, IEnumerable (optional))](https://github.com/TeamDeamonMC/DaemonMC/wiki/API-%E2%80%90-Player#setmapdecorationslong-ienumerable-decorations-ienumerable-optional) - To set map decorations
* [Player.ClearMapDecorations(long)](https://github.com/TeamDeamonMC/DaemonMC/wiki/API-%E2%80%90-Player#clearmapdecorationslong) - To remove map decorations and icons
* [Player.RemoveMapData(long)](https://github.com/TeamDeamonMC/DaemonMC/wiki/API-%E2%80%90-Player#removemapdatalong) - To clear map data