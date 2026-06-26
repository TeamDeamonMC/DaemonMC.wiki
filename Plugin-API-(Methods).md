This page includes all API methods supported by DaemonMC.

Check this page to learn how to use events: [Events](https://github.com/TeamDeamonMC/DaemonMC/wiki/Plugin-API-(Events)#events)

## CommandManager
### Register(Command, Action<Player>)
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

### Unregister(string)
Unregister built-in or other registered commands that you don't need.

```CommandManager.Unregister("about")```

## Entity
All entity variants can be found here [VanillaEntities](https://github.com/TeamDeamonMC/DaemonMC/tree/main/DaemonMC/Entities/VanillaEntities) except ```CustomEntity()``` but its usage is same.
Possible ActorProperties values can be found here [bedrock-samples](https://github.com/Mojang/bedrock-samples/tree/main/behavior_pack/entities) by looking at "properties" values. For example from [bedrock-samples](https://github.com/Mojang/bedrock-samples/tree/main/behavior_pack/entities)

```
  "minecraft:entity": {
    "description": {
      "identifier": "minecraft:pig",
      "spawn_category": "creature",
      "is_spawnable": true,
      "is_summonable": true,
      "properties": {
        "minecraft:climate_variant": {
          "type": "enum",
          "values": [ "temperate", "warm", "cold" ],
          "default": "temperate",
          "client_sync": true
        }
      }
    },
```

We can create

```
ActorProperties.RegisterProperty("minecraft:pig", new ActorProperty(new string[] { "temperate", "warm", "cold" }, "minecraft:climate_variant"));
```

Entity spawn example.

```
public override void OnLoad()
{
    ResourcePackManager.RegisterAnimation("idleAnimation", "controller.animation.humanoid.custom_controller", "animation.humanoid.custom.Rocky");
    ActorProperties.RegisterProperty("minecraft:pig", new ActorProperty(new string[] { "temperate", "warm", "cold" }, "minecraft:climate_variant"));
}

var entity = new Spider();
entity.Position = Vector3(0, 0, 0);
entity.Skin = Skin.Create("Plugins/skin.png", "Plugins/geometry.json"); //Warning: This feature is exclusive for CustomEntity entities.
entity.NameTag = "Rocky";
entity.SpawnAnimation = "idleAnimation";
entity.Properties.UpdateEntry(0, 2); //this matched registered property at OnLoad(): 0 is index for climate_variant, 2 is property (in this case cold, according to registered property 0 - "temperate", 1 - "warm", 2 - "cold")
entity.Spawn(world);
```

### Despawn()
Despawns entity.

```entity.Despawn();```

### MoveTo(Vector3)
Move entity to specified location.

```entity.MoveTo(new Vector3(10, -20, 15))```

### Properties.UpdateEntry(int, int/float);
Update entities properties registered by ActorProperties.RegisterProperty. Read more about how to use properties in [Entity](https://github.com/TeamDeamonMC/DaemonMC/wiki/Plugin-API-(Methods)#entity) tab.
```Properties.UpdateEntry(0, 2);```

### PlayAnimation(string, long(optional))
Broadcast (long = (default -1)) or send to only one player (long - player.EntityID) entity animation registered by ResourcePackManager [RegisterAnimation](https://github.com/TeamDeamonMC/DaemonMC/wiki/Plugin-API-(Methods)#registeranimationstring-string-string-stringoptional).

```entity.PlayAnimation("CustomSpawnAnimation")```

### SetFlag(ActorFlags, Bool)
Enable (Bool - true) or disable (Bool - false) [ActorFlags](https://github.com/TeamDeamonMC/DaemonMC/blob/main/DaemonMC/Network/Enumerations/ActorFlags.cs) data for the entity.

```entity.SetFlag(ActorFlags.ONFIRE, true);```

### SetNameTag(string)
Change entity display name that other players can see.

```entity.SetNameTag($"Mod {player.username}")```

### Spawn(World)
Spawns entity in specified world.

```entity.Spawn(world);```

## Form
Forms are way to make UI in the game. Below you can find how to build and send each type of forms. Every form is sent with ```player.SendForm(form, formAction)``` and need to have action void ```void formAction(Player player, string response)``` that will get called when player submitted form.

### CustomForm()
CustomForm example with all possible components.
More information about components usage and features you can find in [Form Components](https://github.com/TeamDeamonMC/DaemonMC/wiki/Plugin-API-(Methods)#form-components) selection
```
var form = new CustomForm();
form.Title = "Form title";
form.Content.Add(new Label("label test"));
form.Content.Add(new Dropdown("dropdown test", new List<string>() { "option1", "option2" }, "option1"));
form.Content.Add(new Input("input test", "username", "steve11"));
form.Content.Add(new Slider("slider test", 0, 10, 2));
form.Content.Add(new StepSlider("step slider test", new List<string>() { "value1", "value2", "value3", "value4" }, "value2"));
form.Content.Add(new Toggle("toggle test", true));
player.SendForm(form, formAction);
```

![customform](https://github.com/user-attachments/assets/9379c200-f2c3-4238-9c4f-0327a6ed3ac9)

To access this form values you will need to deserialize received data that in this case is string[]; And now you can access every data field. Data field count is starting from first added component labels including. Example is showing how to access data from this custom form example.
```
private void formAction(Player player, string response)
{
    var data = JsonConvert.DeserializeObject<string[]>(response); //we need to convert data to string array

    Log.debug(data[0]); //first content added so this output is "label test"
    Log.debug(data[1]); //here we got "option1" or "option2" depens on what was choosen
    Log.debug(data[2]); //"steve11" or anything that was typed in
    Log.debug(data[3]); //"1" to "10" - slider value
    Log.debug(data[4]); // "value1" to "value4" - value where slider was set on
    Log.debug(data[5]); //"true" or "false"
}
```

### ModalForm()
Modal form is simplest form type. It supports two buttons.
```
var form = new ModalForm();
form.Title = "Form title";
form.Content = "Form text";
form.Button1 = "yes";
form.Button2 = "no";
player.SendForm(form, formAction);
```

![modalform](https://github.com/user-attachments/assets/9092763b-84e6-4c49-947d-f94059e116b3)

In action you will get button title that player clicked on.
```
private void formAction(Player player, string response)
{
    Log.debug(response); //this can be "yes" or "no"
}
```

### SimpleForm()
Simple form can contain multiple buttons.
```
var form = new SimpleForm();
form.Title = "Form title";
form.Content = "Form text";
form.Buttons = new List<Button>() { new Button("simple button"), new Button("button with pic", "textures/items/apple"), new Button("button with external pic", "https://imagesiteabcd.aa/image.png") };
player.SendForm(form, formAction);
```

![simpleform](https://github.com/user-attachments/assets/2f957347-6e11-4f13-b78f-5e5b0e192ffa)

In action you will get data that button title that player clicked on.
```
private void formAction(Player player, string response)
{
    Log.debug(response); //this can be "simple button", "button with pic" or button with external pic"
}
```

## Form Buttons
### Button(string, string(optional));
Form buttons are components that can be use **only** by [SimpleForm()](https://github.com/TeamDeamonMC/DaemonMC/wiki/Plugin-API-(Methods)#simpleform) form type.

This example shows how to have button with texture from your resource pack. If you need picture for button this is recomended approach because loading picture from external link will take more time.

To load picture from external resources just use picture link like **https://imagesiteabcd.aa/image.png** instead of **"textures/items/apple"**.
And to have button without picture optional value is not needed.

```new Button("button with pic", "textures/items/apple")```

## Form Components
Form components are components that can be used **only** by [CustomForm()](https://github.com/TeamDeamonMC/DaemonMC/wiki/Plugin-API-(Methods)#customform) form type.

### Dropdown(string, List<string>, string(optional))
Dropdown is component which player can use to choose values from dropdown added to CustomForm.
In this example dropdown title will be **"dropdown test"**, dropdown options are stored in string list: **"option1"** and **"option2"** and **"option1"** is optional value that will show up as default selected value in dropdown.

```new Dropdown("dropdown test", new List<string>() { "option1", "option2" }, "option1")```

### Input(string, string, string(optional))
Input is component that player can use to enter text.
In this example **"input test"** is title for this component, **"username"** is placeholder and will appear before player click on input that is when input is inactive and **"steve11"** is optional value that will be already typed in this input field.

```new Input("input test", "username", "steve11")```

### Label(string)
Label is simplest component, it's just text component. Simple text will appear in form with this component that is this case is `"label test"`.

```new Label("label test")```

### Slider(string, int, int, int(optional))
Slider is component that can be used to choose between numeric values using slider.
In this example **"slider test"** is title for this component, **"0"** is slider minimum value, **10** in this case is maximum value and **2** is optional value that will set slide in specified default value.

```new Slider("slider test", 0, 10, 2)```

### StepSlider(string, List<string>, string(optional))
StepSlider is something between Slider and Dropdown. Instead of numeric values like with Slider you can choose between string values using StepSlider.
In this example **"step slider test"** is title for this component, **"value1", "value2", "value3", "value4"** are values that player will be able to slide between and **"value2"** is optional value that will set slider in specified position.

```new StepSlider("step slider test", new List<string>() { "value1", "value2", "value3", "value4" }, "value2")```

### Toggle(string, bool(optional))
Toggle is simple component that appears as switch in form UI. Player can choose between enable or disable that will be true and false in bool.
In this case **"toggle test"** is title for this component and **true** is optional value for this toggle to set it enabled or disabled.

```new Toggle("toggle test", true)```

## Inventory
Inventory is used to store Player items. It is accessible using ```Player.Inventory```
### GetHand()
This function will return ```Item``` that player is holding in his hand or ```Air``` if player is not holding any item.

```Log.debug(inventory.GetHand()) //[DEBUG] IronSword```

### OnChest(Item);
Put armor item on Player's chest.

```inventory.OnChest(new Items.VanillaItems.DiamondChestplate());```

### OnFeet(Item);
Put armor item on Player's feet.

```inventory.OnFeet(new Items.VanillaItems.NetheriteBoots());```

### OnHead(Item);
Put armor item on Player's head.

```inventory.OnHead(new Items.VanillaItems.NetheriteHelmet());```

### OnLegs(Item);
Put armor item on Player's legs.

```inventory.OnLegs(new Items.VanillaItems.DiamondLeggings());```

### Set(int, int, Item);
Put item in player's inventory. In this first int is container id and second is slot. Slot range is 0 - 35. 0 - 10 are also player's hotbar slots. 10 - 35 the rest inventory slots that are visable only when opening inventory.
This example is showing how to put item in player's inventorys 2nd slot that is also hotbar 2nd slot. 0 is 1st slot.

```Inventory.Set(0, 1, new Items.VanillaItems.DiamondLeggings());```

### Send(int, int, Item);
Similar to ```set``` but difference between ```Set``` and ```Send``` is that Send wont save item in player's inventory but just send it for visual effects.

```Inventory.Send(0, 1, new Items.VanillaItems.DiamondLeggings());```

## Player
### AddEffect(Effect, int(optional), bool(optional)))
Apply effect to player. First variable is ```Effect``` All possible effect values can be found here [Effects.cs](https://github.com/TeamDeamonMC/DaemonMC/blob/main/DaemonMC/Network/Enumerations/Effects.cs), second variable is optional effect duration in ticks variable. Default value is ```-1``` that will apply for infinite time, last variable is bool that to show or hide effect particles. ```true``` to show particles, ```false``` to hide. Default value is ```true```
This example will apply Fire Resistance effect for 200 ticks or 10 seconds. Player can have multiple different effects at the same time.

```player.AddEffect(Effects.FireResistance, 200)```

### ChangeWorld(World, Vector3)
Transfer player to another World.

```player.ChangeWorld("SkyWars", new Vector3(0, 40, 0)) //"SkyWars" is world name for world found in worlds folder "SkyWars.mcworld"```

### ClearTitle()
Clear all on-screen titles and popups.

```player.ClearTitle()```

### HideBossBar()

Destroy and hide bossbar that was created using [ShowBossBar(string, float, float (optional))](https://github.com/TeamDeamonMC/DaemonMC/wiki/Plugin-API-(Methods)#showbossbarstring-float-float-optional).

```player.HideBossBar()```

In case if you just want to update bossbar values you don't need to use [HideBossBar()](https://github.com/TeamDeamonMC/DaemonMC/wiki/Plugin-API-(Methods)#hidebossbar). Instead you can use these methods:

[SetBossBarColor(BossBarColor)](https://github.com/TeamDeamonMC/DaemonMC/wiki/Plugin-API-(Methods)#setbossbarcolorbossbarcolor) - to update bossbar color

[SetBossBarTitle(string)](https://github.com/TeamDeamonMC/DaemonMC/wiki/Plugin-API-(Methods)#setbossbartitlestring) - to update bossbar title

[SetBossBarValue(float)](https://github.com/TeamDeamonMC/DaemonMC/wiki/Plugin-API-(Methods)#setbossbarvaluefloat) - to update bossbar value

### Kick(String)
Disconnect player from the server with message.

```player.Kick("You have been kicked");```

### MoveTo(Vector3)
Move player to specified location. (For longer distances use [Teleport(Vector3)](https://github.com/TeamDeamonMC/DaemonMC/wiki/Plugin-API-(Methods)#teleportvector3))

```player.MoveTo(new Vector3(10, -20, 15))```

### PlayAnimation(string, bool(optional))
Broadcast (Bool - true) or send to only player itself (Bool - false) animation registered by ResourcePackManager [RegisterAnimation](https://github.com/TeamDeamonMC/DaemonMC/wiki/Plugin-API-(Methods)#registeranimationstring-string-string-stringoptional).

```player.PlayAnimation("CustomSpawnAnimation")```

### RemoveEffect(Effect)
Remove effect from player that have been added using [AddEffect(Effect, int(optional), bool(optional)))](https://github.com/TeamDeamonMC/DaemonMC/wiki/Plugin-API-(Methods)#addeffecteffect-intoptional-booloptional) and it's duration is not ended.

### Send(Packet)
Send custom data packet.
```
SetActorData setActorData = new SetActorData
{
   EntityId = 22,
   Metadata = new Dictionary<ActorData, Metadata>() { { ActorData.VISIBLE_MOB_EFFECTS, new Metadata(1) } }
};
player.Send(setActorData);
```

### SendAbilities(byte, byte)
Change player permission levels.

```player.SendAbilities(3, 0) //playerPermissions, commandPermissions```

### SendChatMessage(string, string)
Send chat message from specific source.

```player.SendChatMessage("hi hi text message", "Bot1")```

![chatmessage](https://github.com/user-attachments/assets/cc5a7fa2-83af-42ae-99f4-4bbe0e2da09e)

### SendActionBarTitle(String, int(optional), int(optional), int(optional))
Send action bar messsage.

```player.SendActionBarTitle("hi hi text message");```

![actionbar](https://github.com/user-attachments/assets/b4bb98d0-b208-4d82-a895-15bd1d295565)

### SendJukeboxPopup(String)
Send jukebox like message popup.

``` player.SendJukeboxPopup("hi hi text message");```

![jukeboxpopup](https://github.com/user-attachments/assets/2df46bae-803c-434f-96cb-0717091ccbcd)

### SendLevelEvent(Vector3, LevelEvents, int(optional))
Send [LevelEvent](https://github.com/TeamDeamonMC/DaemonMC/blob/main/DaemonMC/Network/Enumerations/LevelEvent.cs) to specified player.

```player.SendLevelEvent(new Vector3(10, -50, 20), LevelEvents.ParticlesEvaporate);```

### SendMetadata(Bool)
Send to player itself (Bool - false) or broadcast (Bool - true) to every player this player updated metadata values.

```player.SendMetadata(true);```

### SendMessage(String)
Send chat message to specified player.

```player.SendMessage("hi hi text message");```

![message](https://github.com/user-attachments/assets/366af524-8062-40a6-a976-4f287629ffbd)

### SendPopup(String)
Send tooltip like message popup.

```player.SendPopup("hi hi text message");```

![popup](https://github.com/user-attachments/assets/9e23ccac-7b5c-4686-8710-039c0a076ef4)

### SendTip(String)
Send tooltip message.

```player.SendTip("hi hi text message");```

![tip](https://github.com/user-attachments/assets/fceaadae-7a8e-4eb7-a5b9-7777f3f815f9)

### SendTitle(String, String(optional), int(optional), int(optional), int(optional))
Send title and subtitle messages.

```player.SendTitle("hi hi text message", "more text");```

![title](https://github.com/user-attachments/assets/12b529e1-dddc-45cb-8afd-a9a0dd9814eb)

### SetBossBarColor(BossBarColor)
Set color of the bossbar. Color values can be found in `BossBarColor` class.

```player.SetBossBarColor(BossBarColor.Yellow);```

Possible BossBarColor values are:
`Pink, Blue, Red, Green, Yellow, Purple, RebeccaPurple, White`

![bossbarcolor](https://github.com/user-attachments/assets/e41b97e1-0a67-47c0-a0a5-c0b5ef3df995)

### SetBossBarTitle(string)
Set title of the bossbar.

```player.SetBossBarTitle("Current streak");```

### SetBossBarValue(float)
Set value of the bossbar how full it should be. Minimum value is 0.0f and max value is 1.0f.

```player.SetBossBarValue(0.4f);```

### SetFlag(ActorFlags, Bool)
Enable (Bool - true) or disable (Bool - false) [ActorFlags](https://github.com/TeamDeamonMC/DaemonMC/blob/main/DaemonMC/Network/Enumerations/ActorFlags.cs) data for the player.

```player.SetFlag(ActorFlags.ONFIRE, true);```

### SetNameTag(string)
Change player display name that other players can see.

```player.SetNameTag($"Mod {player.username}")```

### SetPermissions(PermissionSet)
Set custom player permissions using [PermissionSet](https://github.com/TeamDeamonMC/DaemonMC/blob/e36cd5715e9782e6fa41adc1b23315c13beb5d32/DaemonMC/Utils/Game/AbilitiesData.cs#L23) values.

```player.SetPermissions(new PermissionSet() { Build = true, Mine = false, AttackMobs = true });```

### ShowBossBar(string, float, float (optional))
Initialize and show bossbar to the player.
From code below value `10` is telling in how many blocks bossbar should be split. Value `0.3f` is percentage value of the bossbar how full it should be. It's minimum value is always 0.0f and max value is 1.0f.

```player.ShowBossBar("Current streak", 10, 0.3f);```

![bossbar](https://github.com/user-attachments/assets/e019d4e3-8392-4fd7-98dd-2150594842c5)

In case if you just want to update bossbar values you don't need to use [HideBossBar()](https://github.com/TeamDeamonMC/DaemonMC/wiki/Plugin-API-(Methods)#hidebossbar). Instead you can use these methods:

[SetBossBarColor(BossBarColor)](https://github.com/TeamDeamonMC/DaemonMC/wiki/Plugin-API-(Methods)#setbossbarcolorbossbarcolor) - to update bossbar color

[SetBossBarTitle(string)](https://github.com/TeamDeamonMC/DaemonMC/wiki/Plugin-API-(Methods)#setbossbartitlestring) - to update bossbar title

[SetBossBarValue(float)](https://github.com/TeamDeamonMC/DaemonMC/wiki/Plugin-API-(Methods)#setbossbarvaluefloat) - to update bossbar value

### Teleport(Vector3)
Teleport player to specified location.

```player.Teleport(new Vector3(10, -20, 15));```

### Transfer(String, ushort)
Transfter player to other server.

```player.Transfer("mc.cobwebsmp.com", 19132);```

## ResourcePackManager
### RegisterAnimation(string, string, string, string(optional))
Register animation found in your servers resource pack.

```ResourcePackManager.RegisterAnimation("CustomSpawnAnimation", "controller.animation.humanoid.custom_controller", "animation.humanoid.custom.spawnAnimation");```

## Skin
### Create(string, string)
This function create Skin object from provided .png texture and .json geometry data.

```Skin entitySkin = Skin.Create("Plugins/vipchest.png", "Plugins/vipchest.json");```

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

### ClearTitle()
Clear all on-screen titles and popups.

```world.ClearTitle()```

### Send(Packet)
Send custom data packet to all players in this World.
```
SetActorData setActorData = new SetActorData
{
   EntityId = 22,
   Metadata = new Dictionary<ActorData, Metadata>() { { ActorData.VISIBLE_MOB_EFFECTS, new Metadata(1) } }
};
world.Send(setActorData);
```

### SendActionBarTitle(String, int(optional), int(optional), int(optional))
Send action bar messsage.

```world.SendActionBarTitle("hi hi text message");```


### SendBlock(Block, int, int, int)
Send block update to all players in this World using block coordinate system.

```world.SendBlock(new DiamondBlock(), 10, 5, 2);```

### SendBlock(Block, Vector3)
Send block update to all players in this World using player position coordinate system.

```world.SendBlock(new DiamondBlock(), player.Position);```

### SendChatMessage(string, string)
Send chat message from specific source.

```world.SendChatMessage("hi hi text message", "Bot1")```

![chatmessage](https://github.com/user-attachments/assets/cc5a7fa2-83af-42ae-99f4-4bbe0e2da09e)

### SendJukeboxPopup(String)
Send jukebox like message popup.

``` world.SendJukeboxPopup("hi hi text message");```

![jukeboxpopup](https://github.com/user-attachments/assets/2df46bae-803c-434f-96cb-0717091ccbcd)

### SendLevelEvent(Vector3, LevelEvents, int(optional))
Send [LevelEvent](https://github.com/TeamDeamonMC/DaemonMC/blob/main/DaemonMC/Network/Enumerations/LevelEvent.cs) to all players in this World.

```world.SendLevelEvent(new Vector3(x, y, z), LevelEvents.ParticlesEvaporate);```

### SendMessage(String)
Send chat message.

```world.SendMessage("hi hi text message");```

![message](https://github.com/user-attachments/assets/366af524-8062-40a6-a976-4f287629ffbd)

### SendPopup(String)
Send tooltip like message popup.

```world.SendPopup("hi hi text message");```

![popup](https://github.com/user-attachments/assets/9e23ccac-7b5c-4686-8710-039c0a076ef4)

### SendTitle(String, String(optional), int(optional), int(optional), int(optional))
Send title and subtitle messages.

```world.SendTitle("hi hi text message", "more text");```

![title](https://github.com/user-attachments/assets/12b529e1-dddc-45cb-8afd-a9a0dd9814eb)


### SendTip(String)
Send tooltip message.

```world.SendTip("hi hi text message");```

![tip](https://github.com/user-attachments/assets/fceaadae-7a8e-4eb7-a5b9-7777f3f815f9)


### SetBlock(Block, int, int, int, bool(optional))
Place real block in specified world using block coordinates system. Bool let's disable sending block updates. Setting bool to false is recomended for creating large structures so it won't overload networking.
If bool is set to false you will need to resend chunks to players right after `SetBlock`.

```world.SetBlock(new DiamondBlock(), 10, 5, 2);```

### SetBlock(Block, Vector3, bool(optional))
Place real block in specified world from player position. Usage is same as [SetBlock(Block, int, int, int, bool(optional))](https://github.com/TeamDeamonMC/DaemonMC/wiki/Plugin-API-(Methods)#setblockblock-int-int-int-booloptional)
