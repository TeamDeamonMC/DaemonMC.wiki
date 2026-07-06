# Entity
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

## Despawn()
Despawns entity.

```entity.Despawn();```

## MoveTo(Vector3)
Move entity to specified location.

```entity.MoveTo(new Vector3(10, -20, 15))```

## Properties.UpdateEntry(int, int/float);
Update entities properties registered by ActorProperties.RegisterProperty. Read more about how to use properties in [Entity](https://github.com/TeamDeamonMC/DaemonMC/wiki/Plugin-API-(Methods)#entity) tab.
```Properties.UpdateEntry(0, 2);```

## PlayAnimation(string, long(optional))
Broadcast (long = (default -1)) or send to only one player (long - player.EntityID) entity animation registered by ResourcePackManager [RegisterAnimation](https://github.com/TeamDeamonMC/DaemonMC/wiki/Plugin-API-(Methods)#registeranimationstring-string-string-stringoptional).

```entity.PlayAnimation("CustomSpawnAnimation")```

## SetFlag(ActorFlags, Bool)
Enable (Bool - true) or disable (Bool - false) [ActorFlags](https://github.com/TeamDeamonMC/DaemonMC/blob/main/DaemonMC/Network/Enumerations/ActorFlags.cs) data for the entity.

```entity.SetFlag(ActorFlags.ONFIRE, true);```

## SetNameTag(string)
Change entity display name that other players can see.

```entity.SetNameTag($"Mod {player.username}")```

## Spawn(World)
Spawns entity in specified world.

```entity.Spawn(world);```
