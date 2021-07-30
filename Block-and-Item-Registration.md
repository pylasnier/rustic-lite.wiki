## Registries
Blocks and Items are registered using `DeferredRegister` objects, which should be declared as constants:<br />
```
public static final DeferredRegister<Block> BLOCKS = DeferredRegister.create(ForgeRegistries.BLOCKS, MODID);
public static final DeferredRegister<Item> ITEMS= DeferredRegister.create(ForgeRegistries.ITEM, MODID);
```
### Adding to event bus
After all blocks and items are registered (shown next), the registries must be added to the mod event bus. This is typically done in the mod base class.
```
IEventBus modEventBus = FMLJavaModLoadingContext.get().getModEventBus();
ITEMS.register(modEventBus);
BLOCKS.register(modEventBus);
```
## Registering Blocks and Items
Typically in ModBlocks and ModItems classes, blocks and items are registered and associated registry objects are declared using the `DeferredRegister#register` overload:
```
public static final RegistryObject<Block> MY_BLOCK = myBlockBLOCKS.register(blockName, blockSupplier)
public static final RegistryObject<Item> MY_ITEM = ITEMS.register(itemName, itemSupplier)
```
The block and item suppliers take the lambda form `() -> new Block(myProperties)`. Classes that extend `Block` and `Item` can be used for blocks and items with specific characteristics. The [properties](https://github.com/pylasnier/rustic-lite/wiki/Block-and-Item-Properties) of blocks and items are passed to the constructors.

NOTE: every block that you would like to be pick up-able as an item must also be registered as a `BlockItem` to the items registry.