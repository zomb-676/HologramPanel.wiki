# Developer Guide

note that Hologram Panel is api is still not stable

## Create your plugin

your plugin should implementation `IHologramPlugin` interface  
on platforms like neoforge, just annotate your class with `@HologramPlugin`,
you can adjust some configurations in the annotation

the location will be used to indicate your plugin

```kotlin
@EfficientConst
fun location(): ResourceLocation
```

the target class should return the class instance you want to get

```kotlin
@EfficientConst
fun targetClass(): Class<V>
```

## HologramContext

the `HologramContext` class holds all the context information
when a Hologram Widget (will call it`Hologram` in the following contents) should
be created, also with some useful helper class
provided. Note that, the `STREAM_CODEC` is not none-exception,
if you want to decode it you should take care, the `encode` is always
safe.

## Register Component Provider

the `ComponetProvider<T:HologramContext, V>` is the base class
you should do to add your component. `Holograms` are designed data driven, the `hologram`
will be partial re-build the part that the understandably changes, this is implemented
by the class called `Remember`. Remember tact, `ComponentProvider` is singleton and
registered on both physical sides. The build part will be written
in detail later.

## ServerProvider

In most cases. The client doesn't know the information you want
to display or interact. So here, you should use `ServerDataProvider`
which is designed to communicate with server.

```kotlin
fun appendServerData(additionData: CompoundTag, targetData: CompoundTag, context: T): Boolean
```

`targetData` will be synced back to the client, you should write
data to it. Please take attention that, there may be many `Hologram` syncing,
so make sure to reduce redundant data to server
network pressure. The returned bool will be used to know if data
is changed or not. Return true in most cases.

In some cases, the context can't provide enough information for you
to get the data you want on server, use the function below

```kotlin
fun additionInformationForServer(additionData: CompoundTag, context: T) {}
```

write data to `additionData`, this is run on the logic client, and
on logic server, it is at `appendServerData`, the same name parameter

## Remember

the `Remember` class is designed to avoid repeat memory allocation,
store data and notify data dirty. When the data you want to display changes.
It is not singleton, each `context`/`Hologram` has a corresponding `Remember`.
There are three types of data holders

| type   | tick  | sync  | usage                    |
|--------|-------|-------|--------------------------|
| client | true  | false | data get from client     |
| server | true  | true  | data get from server     |
| keep   | false | false | reuse data cross rebuild |

## Append Component

`Holograms` are made of components, you can add component by the function
`appendComponent`, the `HologramWidgetBuilder<T>` is the helper instance
which you will mainly use. get the corresponded context from it.

#### builder usage

the builder is designed to use in a dsl way, so using kotlin can
get the best experience. java is also supported.

a typical example is as follows

```kotlin
override fun appendComponent(
    builder: HologramWidgetBuilder<BlockHologramContext>,
    displayType: DisplayType
) {
    val context = builder.context
    val remember = context.getRememberData()
    //the first parameter is the identity id
    val progresses = remember.keep(0) { List(4) { ProgressData() } }
    val data by remember.server(1, ByteArray(0), Arrays::equals) { tag ->
        tag.getByteArray("campfire")
    }
    if (data.isEmpty()) return
    val buffer = context.warpRegistryFriendlyByteBuf(data)
    val cookingProgresses = IntArray(4) { buffer.readVarInt() }
    val cookingTimes = IntArray(4) { buffer.readVarInt() }
    val items = List(4) {
        ItemStack.OPTIONAL_STREAM_CODEC.decode(buffer)
    }
    //get the data end, start to append data

    if (items.all(ItemStack::isEmpty)) return
    //here is a single component
    builder.single("cooking") {
        //in component, we add RenderElement
        repeat(4) { index ->
            val itemStack = items[index]
            if (itemStack.isEmpty) return@repeat
            val cookingProgress = cookingProgresses[index]
            val progress = progresses[index].current(cookingProgress).max(cookingTimes[index])
            //itemStack() will add an element which render a itemStack
            itemStack(itemStack).setPositionOffset(2, 2).noCalculateSize()
            //text element, will offset, z layer, scale and disable layout collision
            text("${progress.remain / 20}s").setPositionOffset(8, 11).setAdditionLayer(200).setScale(0.9)
                .noCalculateSize()
            //working progress element
            workingTorusProgress(progress)
        }
    }
}
```

the `Compoent` is divided into `group`/`lazyGroup` and `single`, the group types has a filed called `collapse`,
player can change this state by press `tab`, `group` is not collapse and `lazy` is collapsed by default,
`lazyGroup`'s content will not be loaded immediately and will only be used when player manually de-collapses it

## Layout Rule

the components are layout one by one vertically. render one, then another
at the next line, with left side aligned.

`single` type component can hold arbitrary `RenderElement`.They are layout
in a horizontal way. render one, then another, with second's left-up aligned to
first's right-up, also a horizontal padding is added.

If you want to layout `RenderElemnt` in a vertical way. You can use the `VerticalBox`
`RenderElement`, which support that.

There is all the `RenderElment` we have provided yet.  
`HologramWidgetBuilder.Helper` provided by `HologramWidgetBuilder` supplies functions 
to build them

| class name                      | description                                                          | interact                     |
|---------------------------------|----------------------------------------------------------------------|------------------------------|
| EntityRenderElement             | render an entity, you should set a enough big scale                  |                              |
| StringRenderElement             | render `net.minecraft.network.chat.Component`                        |                              |
| ScreenTooltipElement            | `ClientTooltipComponent` tips, in vanilla, the bundle item           |                              |
| ItemStackElement                | render `ItemStack`, can control if use                               | display the looking item     |
| InteractiveItemElement          | parameter indicates the slot index in `Capability`                   | support take and store items |
| ItemsElement                    | list version, will collapse item, exceed `ItemStack.getMaxStackSize` | display the looking item     |
| InteractiveItemsElement         | list version, always will have empty space for quick store           | support take and store items |
| TextureAtlasSpriteRenderElement | render `TextureAtlasSprite`                                          |                              |
| ProgressBarElement              | abstract base class for elements that require `ProgressData`         |                              |
| EnergyBarElement                | build in energy style                                                |                              |
| FluidBarElement                 | build in fluid style                                                 |                              |
| WorkingArrowProgressBarElement  | build in machine working style, like arrow in furnace                |                              |
| WorkingCircleProgressElement    | build in machine working style, support circle and torus             |                              |
| VerticalBox                     | layout element in a vertical way                                     |                              |

## Provider Applies Rule

All the provider will be applied together if target satisfied the `targetClass` 
you returned. But in some cases, you may want a difference

### Replace/Upgrade

In some cases, the target has already been provided the all or partial of the 
information you want to display, but you want you to replace or upgrade that.

```kotlin
fun replaceProvider(target: ResourceLocation): Boolean = false
```
if return is true, the target will be replaced and not applied.

### For Performance

Sometimes, you’re forced to target a class which is high in the inheriting tree,
but you can defer that one or some types will never need this provider, so the 
provider is no need to do meaningless query works.

```kotlin
fun appliesTo(context: T, check: V): Boolean = true
```

## HologramTicket

HologramPanel use a system called `HologramTicket` to control if a `Hologram`
should live or not. Note that, `Hologram` will must be removed if the `Context`
is not valid anymore. For blocks, the `Block`(not `BlockState`) changes,
for entity, the `Entity` is `removed`

your provider that make `Hologram` live longer or shorter by `TicketAdder`

`HologramTicket` are dived by `isCritical`, rule is straightforward  
any **critical false** will be considered invalid  
then, any **none-critical ture** will be considered valid

## PopUp System

this system is designed to `popUp` `Hologram` without player's manual see.
do this by `HologramClientRegistration` in `IHologramPlugin#registerClient`  
just return `HologramTicket` when you want to `popUp

## Hide

```kotlin
/**
 * @param block interrupt the creation chain if target this block
 */
fun hideBlock(block: Block) {
    hideBlocks.add(block)
}

/**
 * @param entityType interrupt the creation chain if target this entity
 */
fun hideEntity(entityType: EntityType<*>) {
    hideEntityTypes.add(entityType)
}

/**
 * @param code interrupt the creation chain if target this entity
 */
fun hideEntity(code: Predicate<Entity>) {
    hideEntityCallback.add(code)
}
```

# Debug

All hologram debug commands are under `/hologram_panel debug ...`
there we have debug_layer, debug_box(display hologram create, hologram data sync, hologram remove`, debug_debug_widget, debug_network_usage