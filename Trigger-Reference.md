Trigger | Condition | Data | Notes
--- | --- | --- | ---
chat | the player sends a chat message | pattern: a regex pattern; will only trigger if the pattern matches the text. Leave unset or empty for no pattern checking. 
death | the player dies | | SlotData defaults to `all`
move | the player moves or looks around | min-move-distance: minimum distance moved (default 0)<br>max-move-distance: maximum distance moved (default ~2^1023)
hold | the player holds the item in their hand | min-stack-size: minimum stack size (default 0)<br>max-stack-size: maximum stack size (default 64)
unhold | the player stops holding an item | min-stack-size: minimum stack size (default 0)<br>max-stack-size: maximum stack size (default 64)
equip | the player equips an item in a slot | | Equippable slots are taken from the `slots` data
unequip | the player unequips an item from a slot | | Equippable slots are taken from the `slots` data
hit entity | the player hits an entity | min-health-change: minimum damage done (default 0)<br>max-health-change: maximum damage done (default ~2^1023)
break item | the item breaks
consume item | the player consumes the item (only works on food)
modify health | the player's health changes | min-health-change: minimum health received (default -20) <br>max-health-change: maximum damage taken (default 20)
teleport | the player teleports somewhere | min-move-distance: minimum distance moved (default 0)<br>max-move-distance: maximum distance moved (default ~2^1023)
on kill | the player kills something 