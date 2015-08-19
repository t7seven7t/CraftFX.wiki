# Welcome to the CraftFX wiki

## Description
CraftFX allows new custom item creation along with customizable effects and recipes

## Features:
* Create items with customised names, lore, enchantments, and material data for your players to use!
* Recipe system that allows unlimited recipes for each custom item supporting shaped and shapeless crafting as well as furnace smelting.
* TODO: Run as many effects as you want when a player uses a specific item. 
Experience CraftFX's cool dynamic effects system, wearing certain armor may cause your enemies to burn by your fiery wrath! Or perhaps you only fancy a trinket that buffs your defence as long as it's in your inventory. Why not do both and more!? The possibilities are limitless.
See a full list of effects on the wiki here!
* TODO: Numerous ways that players can trigger these effects. See the trigger page!
* TODO: Developers, see the wiki article for creating your own custom effects which can then be loaded by the plugin separately to Bukkit plugins. TODO: Example gun effect
* TODO: Commands to spawn in items

## Developers
CraftFX has no API to speak of but has a simple method to help you hook into it's workings. You can hook into the [ItemRegistry](https://github.com/t7seven7t/CraftFX/blob/rewrite/src/main/java/net/t7seven7t/craftfx/item/ItemRegistry.java) to access all the custom item definitions by:  
`ItemRegistry itemRegistry = CraftFX.getInstance().getItemRegistry()`  
