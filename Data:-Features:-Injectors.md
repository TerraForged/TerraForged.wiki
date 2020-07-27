### Feature Injectors

TerraForged's feature injection system allows datapack authors to add or modify biome features that are placed during chunk generation. This system is non-destructive in that it only changes biome features for TerraForged's use - you can open a vanilla world and it will behave as if TerraForged is not installed.

This system is used by TerraForged itself to add/modify certain features to generation.  
Examples can be found here: [data/terraforged/features/](https://github.com/TerraForged/TerraForged/tree/master/src/main/resources/data/terraforged/features)

The outline of how this system works is as follows:
1. Test whether a biome matches this injector.
2. Test whether any of this biome's features match this injector.
3. Inject the custom feature configuration according to the injector type.

### Injector Types

There are different ways that feature configurations can be injected into a biome's feature list. These are defined by the following injector types:
- replacer - replace the matched feature configuration with this one
- inserter - place this feature configuration before or after the matched one
- appender - add this feature configuration to the start (head) or end (tail) of a feature list

### Injector Configuration

The basic structure of the feature injector configuration is as follows:

```
{
  "biomes": [
    "minecraft:example_biome"
  ],
  "match": [
    [
      "minecraft:example_block"
    ]
  ],
  "stage": "EXAMPLE_DECORATION_STAGE",
  "$injection": {
    // new or modified feature configuration
  }
}
```

#### biomes [optional,wildcard]
The biomes property is a string-list of biome ids that the injector should be applied to.  
This property supports **wildcards** - you can match multiple biomes that start or end with a common string by replacing the end/start (respectively) with a `*` character (ie `minecraft:taiga*` would match the taiga, taiga_hills, taiga_mountains biomes).  
This property is **optional** - if omitted then the injector will be applied to all biomes.

#### match [conditional]
The match property is a list of property-lists.  
Each property-list contains a list of values that the feature must possess in order for it to be considered for injection. For example; if searching for fancy oak trees this might include `["minecraft:fancy_tree", "minecraft:oak_leaves"]`. All properties in a list must be present to match.  
You can configure the match rule with multiple property lists. If a feature matches against any one of these property-lists then the injector will be applied to it.  
This property is **conditional** - it is required in every injector type except for appenders.

#### stage [conditional]
The stage property is used exclusively by feature appenders in place of the 'match' property.  
For context: Biomes group their features into 'generation stages'. These control the order in which certain types of features are placed.  
With the stage property you specify which group of features you are adding your configuration to.  
This property is **conditional** - it is only required for appender injectors. It can be omitted from every other type.

Generation Stages:
 - `LOCAL_MODIFICATIONS` - lakes etc
 - `UNDERGROUND_STRUCTURES` - mineshafts, buried treasure etc
 - `SURFACE_STRUCTURES` - villages, outposts etc
 - `UNDERGROUND_ORES` - ores, silverfish blocks etc
 - `UNDERGROUND_DECORATION` - tbc
 - `VEGETAL_DECORATION` - trees, bushes, grasses etc
 - `TOP_LAYER_MODIFICATION` - ice

#### $injection [required]
The $injection key should be replaced with one of the following the injector keywords:
 - replacer - replace the matched feature - keyword: `"replace"`
 - inserter - place before the matched feature - keyword: `"before"`
 - inserter - place after the matched feature - keyword: `"after"`
 - appender - add to the start of the feature list - keyword: `"head"`
 - appender - add to the end of the feature list - keyword: `"tail"`

The property following this key should be the configuration of the feature that you would like to inject.  
Feature configuration is too varied and complex to list out in detail here. The configurations are actually defined by Mojang rather than TerraForged so there should be documentation by them on how to use it (at the time of writing there does not appear to be any).

TerraForged provides a command to dump all of the vanilla feature configurations, grouped by generation stage, into per-biome json files. This is the best way to familiarise with the configuration system and help you see what sorts of properties could be useful for match rules and such.  

```
/terra data dump
```

The files output into a folder structure at `./data/` with the vanilla feature configurations being under `./data/minecraft/features/`.