# The ModEntryPoint annotation

To know what methods to call when your mod is initialized, Phantom Loader needs some methods to be annotated with the `ModEntryPoint` annotation.

```java
public class ExampleMod {

    @ModEntryPoint
    public static void initialize() {
        ...
    }
}
```

Note that the annotated methods must be `public static` for it to be called from the mod initializer.
There can be as many methods as needed with the same annotation.

Additionally, one can specify some methods to only be called by specific mod loaders or only on the client side for client initialization.

```java
public class ClientInitializer {

    @ModEntryPoint(modLoader = ModEntryPoint.Loader.FORGE)
    public static void initialize() {
        // This method will only be called in the Forge mod
    }

    @ModEntryPoint(side = ModEntryPoint.Side.CLIENT)
    public static void clientInit() {
        // This method will only be called by the client
    }
}
```

# Registering objects

The Phantom Library also provides some abstractions to allow you to register blocks, items, and such without depending on a specific mod loader.

The class `ModRegistry` is the one you should use to register things for your mod.
An instance of this class can be created with `ModRegistry.instantiate("mod_id")` and the returned instance can be used to register items, blocks, block entities, and so on.

It is important to call `ModRegistry#register()` from a method with the `ModEntryPoint` annotation to actually register things.

```java
public class ExampleMod {

    private static final ModRegistry REGISTRY = ModRegistry.instantiate("example"); // Replace "example" with your mod id

    public static final Supplier<Item> TEST_ITEM = REGISTRY.registerItem("test_item"); // Will create an item called "example:test_item"

    @ModEntryPoint
    public static void initialize() {
        REGISTRY.register();
    }
}
```

# Listening to events

The Phantom Library also provides a way to listen to some Forge events and to use their Fabric equivalent directly from the common module.

This can be done by creating a class that implements the `ModEventHandler` interface or the `ClientEventHandler` interface.

```java
public class ModClientEvents implements ClientEventHandler {

    @Override
    public void addItemsToCreativeTab(ResourceKey<CreativeModeTab> resourceKey, Consumer<Supplier<? extends ItemLike>> event) {
        if(resourceKey.equals(CreativeTabsUtils.BUILDING_BLOCKS)) {
            event.accept(ExampleMod.TEST_BLOCK);
        }
    }

    @Override
    public void registerBlockEntityRenderers(RegisterBlockEntityRenderersEvent event) {
        event.register(ExampleMod.CHEST_BLOCK_ENTITY.get(), ChestRenderer::new);
        event.registerItemRenderer(ExampleMod.CHEST_BLOCK);
    }
}
```

For these classes to be found by the Phantom Library, they must be registered as service in a `META-INF/services/io.github.phantomloader.library.events.ClientEventHandler` file. See also the [ServiceLoadeer documentation](https://docs.oracle.com/javase/8/docs/api/java/util/ServiceLoader.html)

The methods declared in these classes will be called by a Forge event handler or by a Fabric initializer.
