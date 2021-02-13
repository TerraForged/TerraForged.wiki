### Structures

#### Compatibility

TerraForged can use modded structures in overworld generation without issue provided they're added to overworld
biomes and their `StructureSeparationSettings` have been registered correctly (or added via datapack).

The programmatic way to register `StructureSeparationSettings` is detailed below. We use the `LoadComplete` event in
the example, but really this can be done at any point _before_ the ChunkGenerator is created (provided that you handle
it in a thread-safe way!). If registered correctly your structure will get its own set of sliders in TerraForged's 
config GUI allowing the user change the spacing/seeding of it 👍

```java
@SubscribeEvent
public static void complete(FMLLoadCompleteEvent event) {
    // Defer to the main thread to avoid (being the cause of) concurrent modification errors
    event.enqueueWork(() -> {
        register(DimensionSettings.OVERWORLD, Structure.MINESHAFT, new StructureSeparationSettings(5, 4, 3));
        register(DimensionSettings.OVERWORLD, Structure.WOODLAND_MANSION, new StructureSeparationSettings(5, 4, 3));
    });
}

public static void register(RegistryKey<DimensionSettings> dimension, Structure<?> structure, StructureSeparationSettings separationSettings) {
    WorldGenRegistries.NOISE_SETTINGS.getOptionalValue(dimension).ifPresent(dimensionSettings -> {
        DimensionStructuresSettings structuresSettings = dimensionSettings.getStructures();
        structuresSettings.getStructures().put(structure, separationSettings); // This is a plain ol' HashMap so you can get/put/remove etc
    });
}
```