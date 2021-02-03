### Datapack Biomes (0.2.2 and above)

As of TerraForged version `0.2.2`, purely data-driven biomes can be used in the TerraForged's overworld generation. The way this can be achieved is by adding the custom biome json files under the "terraforged" namespace, ie:
```
data/terraforged/worldgen/biome/custom_biome.json
```

Any biome located under the `data/terraforged` folder will be assumed to be suitable for use in the overworld. Biomes under `data/minecraft` (or any other namespace) might be intended for the end or nether dimensions so those would only be used under the conditions described [here](https://github.com/TerraForged/TerraForged/wiki/Mod:-Biomes).

TerraForged's command `/terra data dump` will convert all available biomes to json and save them to files under corresponding folders in `.minecraft/data/..`. These can be used as a base for creating custom biomes (by copying to your datapack, renaming, and placing under the folder described above).