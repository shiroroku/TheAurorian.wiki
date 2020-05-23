As of right now only the Moonlight Forge's recipes have CraftTweaker control. If you wish for more please let me know, I personally don't use CraftTweaker so I don't know what's helpful or not.

## Moonlight Forge:
#### Import:
`import mods.theaurorian.MoonlightForge;`
#### Add Recipe:
`mods.theaurorian.MoonlightForge.addRecipe(<theaurorian:moonstonesword>, <minecraft:diamond>, <minecraft:diamond_sword>);`  

This example adds the recipe for a Diamond Sword from a Moonstone Sword and a Diamond.
#### Remove Recipe:
`mods.theaurorian.MoonlightForge.removeRecipe(<theaurorian:moonstonesword>, <theaurorian:aurorianiteingot>, <theaurorian:aurorianitesword>);`

This example removes the recipe for Aurorianite Sword.  

Note: the Moonlight Forge's recipe checker only compares input items as Items, not as a ItemStack. This means item damage and other NBT data on **input** items is ignored.