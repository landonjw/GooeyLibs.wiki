## Button
A button represents an item on the page, and can have behavior that will be invoked when the button is clicked.
These can be reused several times on several different pages, and is encouraged to do so.

## ButtonAction
A button action is instantiated any time a button is clicked in a Gooey interface. This provides context to button's `onClick` methods.
An example use of ButtonAction is
```Button button = GooeyButton.builder()
        .display(new ItemStack(Items.DIAMOND))
        .onClick((action) -> {
            EntityPlayerMP player = action.getPlayer();
            ClickType clickType = action.getClickType();
            Button button = action.getButton();
            Page page = action.getPage();
            // Do Stuff
        })
        .build();
```

## GooeyButton
The base button implementation in GooeyLibs.
An example of the creation of a `GooeyButton` is:
```
Button button = GooeyButton.builder()
        .display(new ItemStack(Items.DIAMOND))
        .title("Hello")
        .lore(Arrays.asList("Line 1", "Line 2"))
        .onClick(() -> doStuff())
        .build();
```
This button will look like the image below, and invoke `doStuff()` when the button is clicked.

![Picture of resulting button](https://i.imgur.com/yrMVPcV.png)

## InventoryListenerButton
A button that is used to interact with the player's inventory while a Gooey Page is open. This should only be used in the `InventoryTemplate`.
This decorates another `Button` and takes on the display of the current inventory slot but will allow for adding extra functionality on slot click.
An example of the creating and using a `InventoryListenerButton` is:
```
Button base = GooeyButton.builder()
    .display(new ItemStack(Items.DIAMOND))
    .onClick(() -> System.out.println("Hello"))
    .build();
InventoryListenerButton button = new InventoryListenerButton(base);
InventoryTemplate template = InventoryTemplate.builder()
    .set(0, button)
    .build();
```
In this example, the first slot in the player's inventory will display whatever is in the player's actual inventory, but when clicked, will print out "Hello".
