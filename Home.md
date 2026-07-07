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
* [ShowBossBar(string, float, float (optional))](https://github.com/TeamDeamonMC/DaemonMC/wiki/API-%E2%80%90-Player#showbossbarstring-float-float-optional) - To initialize the bossbar.
* [HideBossBar()](https://github.com/TeamDeamonMC/DaemonMC/wiki/API-%E2%80%90-Player#hidebossbar) - To destroy the bossbar
* [SetBossBarTitle(string)](https://github.com/TeamDeamonMC/DaemonMC/wiki/API-%E2%80%90-Player#setbossbartitlestring) - To change bossbar title
* [SetBossBarValue(float)](https://github.com/TeamDeamonMC/DaemonMC/wiki/API-%E2%80%90-Player#setbossbarvaluefloat) - To change bossbar value
* [SetBossBarColor(BossBarColor)](https://github.com/TeamDeamonMC/DaemonMC/wiki/API-%E2%80%90-Player#setbossbarcolorbossbarcolor) - To change bossbar color