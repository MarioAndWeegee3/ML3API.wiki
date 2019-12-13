# `RegistryHelper`
To use a `RegistryHelper`, make a new instance. Pass the constructor your mod's id; it is used as the namespace for all of the registries.
## Registering
* `registerItem(String name, Item item)` - Registers the `Item` in `Registry.ITEM`.
* `registerBlock(String name, Block block, ItemGroup group)` - Registers a `Block` in `Registry.BLOCK` and an `Item` in `Registry.ITEM`. It creates a new `BlockItem` for the `Block` and puts it into the given `ItemGroup`.
* `registerBlockEntity(String name, BlockEntityType<?> type)` - Registers the `BlockEntityType` in `Registry.BLOCK_ENTITY`.
* `registerAllItems(Map<String, Item> map)` - Registers all of the `Items` in the map.
* `registerAllBlocks(Map<String, Block> map, ItemGroup group)` - Registers all of the `Blocks` in the map and creates new `BlockItem`s to represent them.
## Logging
There are 2 ways to log with a `RegistryHelper`. 
* Use the `Logger` that's provided.
* Use the `log(String message)` method.
## Other
You can also make new `Identifier`s using the included method `makeId(String name)`.