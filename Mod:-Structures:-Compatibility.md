### Structures

#### Compatibility

TerraForged can use modded structures in overworld generation without issue provided they're added to overworld
biomes and their `StructureSeparationSettings` have been registered correctly (or added via datapack).

The programmatic way to register `StructureSeparationSettings` is detailed below. We use the `LoadComplete` event in
the example, but really this can be done at any point _before_ the ChunkGenerator is created (provided that you handle
it in a thread-safe way!). If registered correctly your structure will get its own set of sliders in TerraForged's 
config GUI allowing the user change the spacing/seeding of it 👍

##### Snippet

```java
@SubscribeEvent
public static void complete(FMLLoadCompleteEvent event) {
    // Defer to the main thread to avoid (being at fault for) concurrent modification errors
    event.enqueueWork(() -> {
        register(DimensionSettings.OVERWORLD, Structure.MINESHAFT, new StructureSeparationSettings(5, 4, 3));
        register(DimensionSettings.OVERWORLD, Structure.WOODLAND_MANSION, new StructureSeparationSettings(5, 4, 3));
    });
}

public static void register(RegistryKey<DimensionSettings> dimension, Structure<?> structure, StructureSeparationSettings separationSettings) {
    WorldGenRegistries.NOISE_SETTINGS.getOptionalValue(dimension).ifPresent(dimensionSettings -> {
        DimensionStructuresSettings structuresSettings = dimensionSettings.getStructures();
        structuresSettings.getStructures().put(structure, separationSettings); // This is a plain ol' HashMap :D
    });
}
```

#### Datapacks

End-users can work-around mods that haven't registered their separation settings by creating a datapack that adds the structures and their settings. A guide for that can be found here:

[User:-Datapacks:-Structures](https://github.com/TerraForged/TerraForged/wiki/User:-Datapacks:-Structures)