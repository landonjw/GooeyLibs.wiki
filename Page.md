## Page

A page defines a user interface that can be sent to a player, and may have behavior when it is opened or closed.
Each page must have a specified `Template`, and can optionally have an `InventoryTemplate`.
The base implementation of a `Page` supplied by GooeyLibs is `GooeyPage`.

You can implement your own pages to add more fine-tuning by implementing the `Page` interface. For an example of this see Asteroids in the cookbook.

## Sending a Page
In order to send a page to a user, you should use the `UIManager`.
This class has two methods for opening a page: 
* `UIManager#openPageForcefully`: This will immediately open the page for the player. If they have a container already open, it is closed.

* `UIManager#openPagePassively`: This will wait for any open container to be closed before opening the page.

## GooeyPage

An example of creating and sending a `GooeyPage` is:
```java
        GooeyButton diamond = GooeyButton.builder()
                .display(new ItemStack(Items.DIAMOND))
                .build();

        GooeyButton emerald = GooeyButton.builder()
                .display(new ItemStack(Items.EMERALD))
                .build();

        GooeyButton dirt = GooeyButton.builder()
                .display(new ItemStack(Blocks.DIRT))
                .build();

        ChestTemplate template = ChestTemplate.builder(6)
                .fill(diamond)
                .row(0, dirt)
                .row(1, emerald)
                .build();

        GooeyPage gooeyPage = GooeyPage.builder()
                .template(template)
                .build();

        UIManager.openUIForcefully((EntityPlayerMP) sender, gooeyPage);
```