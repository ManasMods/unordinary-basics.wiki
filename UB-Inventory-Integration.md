# Integrating Your Mod to Work with the UB Inventory  
This page will describe how you can add an item that will work with the slots inside the UB Inventory, and detail how you can expand said item with more functionality, step by step.

## Creating a Basic UB Item  
All custom items that work with UB Slots must implement the `IUBInventoryItem` interface. Simply implementing said interface and correctly overriding the methods provided will make an item automatically work with UB Slots. Which means that an item that can simply be placed into either the `BACK` or `WAIST` slot would only need some code that looks like this:

```JAVA
public class MyUBItem extends Item implements IUBInventoryItem {

    public MyUBItem (Properties pProperties) {
        super(pProperties);
    }

    @Override
    public CapabilityUBInventory.UBSlot getSlot() {
        return CapabilityUBInventory.UBSlot.BACK;
    }

    @Override
    public int getSlotCount() {
        return 0;
    }

    @Override
    public void renderUsed(PoseStack pPoseStack, int pMouseX, int pMouseY, float pPartialTick, Unordinary_BasicsInventoryScreen screen) {
        //NO-OP
    }

    @Override
    public void addSlots(int windowId, Inventory inventory, Player player, UBInventoryMenu menu, ItemStack stack) {
        //NO-OP
    }
}
```
There are a few things to analyze here. First of, is the `getSlot` method. This method should simply return either `BACK` or `WAIST` from the `UBSlot` enum. This will dictate which slot the item will be able to be placed into. There is currently no way to make an item go in either slot. This method should never return `null`.<br>

The second method we can look into is the `getSlotCount` method. This method should return the amount of item slots that your item needs to implement. Since our item currently has no item slots, it returns `0`. <br>

While our item currently works with UB Slots, it serves no real purpose. Let's look into how we could implement functionality that is commonly desired for UB Slot Items.

## Implementing Capabilities

Capabilities are how we can implement item storage into our items. This tutorial assumes you know the basics about how capabilities work. If you don't, you can check out [this link](https://forge.gemwire.uk/wiki/Capabilities/1.18). It's highly recommended that you learn about capabilities before continuing. <br>

In order to attach capabilities into our item, we'll have to use a `CapabilityProvider`. Unordinary Basics provides an easy to use implementation that you can use for your item called `ItemStackHandlerCapabilityProvider`. It's recommended that you use this implementation, however you can always write your own. We'll be using the provided implementation. <br>

All items have an `initCapabilites` method that we can override to implement our capability. When done, the added code snippet should look like this:
```JAVA
    @Nullable
    @Override
    public ICapabilityProvider initCapabilities(ItemStack stack, @Nullable CompoundTag nbt) {
        return new ItemStackHandlerCapabilityProvider(new ItemStackHandler(12));
    }
```
The provider will automatically save and load the items inside, so you don't have to do anything in order to achieve that like you normally would. Our added item capability will have a capacity of `12`. The `IItemHandler` that this item contains would be of type `ItemStackHandler`. Since our item now contains item slots in its capability, we'll also have to modify the `getSlotCount` method to return `12`. <br>

Still however, while our item technically contains item storage, it's currently inaccessible to the player since none of the slots are rendered inside the `UBInventory`.

## Rendering Inside the UB Inventory

All UB Items contain a method that is called directly inside the Screen for the UB Inventory called `renderUsed`. The method contains arguments that are directly passed from the `renderBg` method inside the Screen. You can technically implement any rendering you want done inside the Screen in this method, however we'll be using the method to render an inventory for our item inside the UB Inventory. This method won't discuss screens and containers in detail, however, you can watch [this video](https://www.youtube.com/watch?v=T8B-t30zmJw) for more details regarding those two subjects. <br>

***

Regarding semantics, items that are worn on the back slot should usually add the inventory -if they implement one-  on the left of the UB Inventory. Items that are worn on the waist should render their inventories under the hotbar. This is so that no two items are able to overlap. <br>

An implementation that simply renders a texture to the side of the inventory would look like this:
```JAVA
    public static final ResourceLocation TEXTURE = new ResourceLocation(Unordinary_Basics.MOD_ID, "textures/gui/item_slots.png");

    @Override
    public void renderUsed(PoseStack pPoseStack, int pMouseX, int pMouseY, float pPartialTick, Unordinary_BasicsInventoryScreen screen) {
        int imageWidth = 65;
        int imageHeight = 166;

        int x = (screen.width - 176) / 2;
        int y = (screen.height - 166) / 2;

        RenderSystem.setShaderTexture(0,TEXTURE);
        screen.blit(pPoseStack,x - imageWidth + 4,y,0,0,imageWidth,imageHeight);
    }
```
Basically, the method is identical to the `renderBg` method inside any Screen. You can achieve anything you'd like to do, as the code would be identical to code inside a normal Screen. The only thing you should remember is that code inside the `renderUsed` method is rendered **over** other elements.

## Getting Data out of the UB Inventory

The Item Data inside the UB Inventory is contained inside a seperate type of capability called `IUBInventoryHandler` that is attached to every player. The implementation is very similar to `IItemHandler`. Which means that you can access the data inside like you would any other capability. A simple implementation that retrieves the data inside a player's `IUBInventoryHandler` would look like this:

```JAVA
player.getCapability(CapabilityUBInventory.UB_INVENTORY_CAPABILITY).ifPresent(handler -> {
            System.out.println(handler.getStackInSlot(CapabilityUBInventory.SLOT_INDEX.get(CapabilityUBInventory.UBSlot.BACK)));
        });
```
This code will print out the `ItemStack` inside the back slot of the `player` variable. You may have noticed the way we've gotten the index that we used for getting the stack, however. While you can simply use an index, it's better practice to use the `SLOT_INDEX` map. The map will return the correct index for a provided `UBSlot`.
***
The default implementation for `IUBInventoryHandler` provided by Unordinary Basics is the `UBInventoryItemStackHandler` class. Most handlers that are provided can be cast to this class, after checking. The class offers some utility methods, however the interface can also be used on its own to modify, or read data from the UB Slots.
***

## Adding Item Slots

Our item currently renders its inventory onto the screen, however it does not actually add slots. For this, we have to use the aptly named `addSlots` method. This method is fired directly inside the constructor for the UB Inventory's Menu. Since this, we can simply add our slots, like we would in any normal menu. We'd simply have to get the item capability that we'd registered in our item before, and add our slots, binding them to the correct indexes inside the `ItemStackHandler` that is inside our item. An implementation that adds 12 slots would look like this:
```JAVA
    @Override
    public void addSlots(int windowId, Inventory inventory, Player player, UBInventoryMenu menu, ItemStack stack) {
        stack.getCapability(CapabilityItemHandler.ITEM_HANDLER_CAPABILITY).ifPresent(handler -> {
            if (handler instanceof ItemStackHandler){
                ItemStackHandler stackHandler = (ItemStackHandler) handler;
                int index = 0;
                for (int col = 0; col < 3; ++col){
                    for (int row = 0; row < 4; ++row){
                        menu.addSlotEx(new SlotItemHandler(stackHandler,index,8 + col * 18 - 64 + 4,12 + row * 18));
                        ++index;
                    }
                }
            }
        });
    }
```
Since menus normally can't have slots added by external classes, the UB Inventory's menu provides a method named `addSlotEx` to do exactly that.
***
And.. that's it! You've done it! You've added an item that can be worn on the `BACK` slot that contains item capabilities, and 12 slots. Of course, we can expand this further. The rest of this page will detail how you can achieve some extra functionality from UB Items, and technical details. 

# Extra Reading

So... here is some extra information on how some functionality can be implemented. Obviously this is not every thing you can do with UB Inventory, the opportunities are pretty much endless.

## Ticking Items

If you'd like to make it so that your item does a certain action when equipped, such as giving the player potion effects, or perhaps the ability to fly, you can do it quite easily by just checking if the item is equipped on the player in a tick function. In this example, we'll be using the player tick event. The `UBInventoryItemStackHandler` provides a convenience method to check if a certain item exists in a certain `IUBInventoryHandler`, called `isItemEquipped`. The method provides static and non-static versions, we'll be casting the handler to a `UBInventoryItemStackHandler`, if you don't want to do that, you can instead use the static version and pass in your raw handler. With that being said, here's an example on how you can achieve our desired behavior:
```JAVA
    public void playerTick(TickEvent.PlayerTickEvent event){
        if (!event.player.level.isClientSide){
            player.getCapability(CapabilityUBInventory.UB_INVENTORY_CAPABILITY).ifPresent(handler -> {
                if(handler instance of UBInventoryItemStackHandler stackHandler){
                    if(stackHandler.isItemEquipped(MyItems.MyItem)){
                        //DO STUFF
                    }
                }
            });
        }
    }
```

## Getting Vanilla Items to Work With UB Slots

You may have noticed that the only way of making an Item compatible looks to be with the `IUBInventoryItem`, however, if desired, you can make any items that you aren't creating yourself (e.g. vanilla items) to work with UB Slots as well. In order to do this, you'll have to add the items to one of two item tags provided by Unordinary Basics to make items compatible with UB Slots. These two tags are `#unordinary_basics:ub_slot_back` and `#unordinary_basics:ub_slot_waist`, for the back UB Slot and waist UB Slot respectively. Adding items to these tags won't add any options to add functionality to them, you'll have to implement that yourself. <br>

***

**WARNING REGARDING THESE TAGS**  
* You should **NOT** add any items that already implement the `IUBInventoryItem` interface to either of these tags.  
* You should only add an item to **ONE** of these tags.

***

## Syncing with the Client  

Data regarding the UB Inventory is not synced to client directly, which means you can't call `#getCapability` on a player on the client side. Instead, Unordinary Basics provides a class that is automatically synced with the client. To grab an instance of the `IUBInventoryHandler` that is synced correctly, simply call `ClientUBInventoryData#getHandler`. Writing to the instance provided by this class won't actually affect the handler bound to the player, all changes to data regarding the UB Inventory should be done on the server side.

## Slot Indexes

Here is a list of the slot indexes that are present inside the UB Inventory.  

`externalSlots` refers to the amount of slots that are added by equipped items.  

The index ranges are provided in format `[INCLUSIVE - EXCLUDED]`.

***

* `0 - 36` - `Vanilla Inventory`
* `36 - 40` - `Armor Slots`
* `40 - 42` - `Slots added by Unordinary Basics`
* `42 - 42 + externalSlots` - `Slots added by UB Items`
* `42 + externalSlots - 43 + externalSlots` - `Offhand Slot`
* `43 + externalSlots - 48 + externalSlots` - `Crafting and Result Slots` 








