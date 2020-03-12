### World-Gen Blocks

TerraForged introduces a few new block tags under the `forge` namespace which it uses to determine what blocks should be used in base-generation (ie the terrain before biome surface-builders and features have been applied).

These block tags are:

- `forge:wg_stone` - naturally occuring stone types that make up the underground strata
- `forge:wg_dirt` - dirt and top-soils found below the top layer material (usually grass)
- `forge:wg_clay` - clay materials somtimes found under the surface layer(s)
- `forge:wg_sediment` - sands and gravels sometimes found below the top layer
- `forge:wg_erodible` - any material that may be 'eroded' when exposed (usually on mountains/steep hills)

By tagging your mod-blocks accordingly it will allow TerraForged to include them during chunk generation.

### World-Gen Biomes

// todo

