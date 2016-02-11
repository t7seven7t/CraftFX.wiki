Effect | Description | Data
---|---|---
debug | print debug messages to the target
fly | makes the target fly | speed: speed between -1 and 1 to fly at (default 0.1)
message | sends a message to the target | message: the message to send, accepts some placeholders like %name%
burn | sets the target on fire | duration: duration for the target to burn for
bukkit effect | plays a bukkit effect at the target's location | effect-type: [the effect type](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Effect.html#enum_constant_summary)<br>effect-data: data that goes with the effect
disarm | disarms the target of their equipped weapon | duration: how long the item should not be able to be picked up for
lightning | strikes lightning at the target's location
sound | plays a sound to the target | sound: [the sound string](http://minecraft.gamepedia.com/Sounds.json#Sound_events)<br>pitch: pitch (default 1)<br>volume: volume (default 1)
spawn entity | spawns an entity at the target location | entity-type: [the entity type to spawn](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/entity/EntityType.html#enum_constant_summary)
explosion | creates an explosion | power: explosion power (default 4)<br>sets-fire: whether the explosion sets fire to blocks (default false)<br>block-damage: whether the explosion damages blocks (default false)
invisibility | hides the target from all other players 
modify health | changes the health of the target | health-amount: how much to modify the health (+ve values are damage, -ve heals, default 5)
modify food level | changes the food level of the target | feed-amount: how much to modify the food level (+ve values add food, -ve lowers food, default 20)
modify walk speed | changes the walk speed of the target | speed: new walk speed (default 0.1)