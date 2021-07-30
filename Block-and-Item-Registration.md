# Block and Item Registration
## Registries
Blocks and Items are registered using `DeferredRegistry` objects, which should be declared as constants:<br />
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