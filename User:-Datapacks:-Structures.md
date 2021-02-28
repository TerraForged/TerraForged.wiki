#### Mod Structure Settings

"Structure separations settings" tell the chunk generator how to space out each type of structure. Normally mods would simply register these settings to make them 'visible' to other mods that might want to use them (such as TerraForged). Unfortunately, not all mods do do this. As an end-user you could request the mod register their settings [as described here](https://github.com/TerraForged/TerraForged/wiki/Mod:-Structures:-Compatibility), or failing that, create a datapack that adds the missing structures.

#### Adding via datapack

We have provided a template datapack here [TerraForged/Structure_Datapack](https://github.com/TerraForged/Structure_Datapack) which contains the stock vanilla settings. You can download this pack and edit the `overworld.json` file to manually add each missing structure and its settings. You'd need to obtain a list of each mods' structures and the intended separation settings from the mod auther(s).

Note: requires basic knowledge of datapacks and editing json files.