## Page

A page defines a user interface that can be sent to a player, and may have behavior when it is opened or closed.
Each page must have a specified `Template`, and can optionally have an `InventoryTemplate`.
The base implementation of a `Page` supplied by GooeyLibs is `GooeyPage`.

You can implement your own pages to add more fine-tuning by implementing the `Page` interface. For an example of this see Asteroids in the cookbook.

## Creating a Page
An example of creating a `GooeyPage` is:
```java
        GooeyButton button = GooeyButton.builder()
                .display(new ItemStack(Items.DIAMOND))
                .build();

        ChestTemplate template = ChestTemplate.builder(6)
                .fill(button)
                .build();

        GooeyPage page = GooeyPage.builder()
                .template(template)
                .build();
```

## Sending a Page
In order to send a page to a user, you should use the `UIManager`.
This class has two methods for opening a page: 
* `UIManager#openPageForcefully`: This will immediately open the page for the player. If they have a container already open, it is closed.

* `UIManager#openPagePassively`: This will wait for any open container to be closed before opening the page.

Following the previous [example](https://github.com/landonjw/GooeyLibs/wiki/Page#creating-a-page) and assuming we have an `EntityPlayerMP` named `player`, an example of opening a page for a player is:
```java
UIManager.openPageForcefully(player, page);
```

## GooeyPage

An example of creating and sending a `GooeyPage` is:
```java
        GooeyPage gooeyPage = GooeyPage.builder()
                .template(template) // Defines the template to be used on the page
                .title("Hello") // Defines the title of the container
                .onClose((action) -> { // Defines the functionality that should occur when the page is closed
                    Page page = action.getPage();
                    EntityPlayerMP player = action.getPlayer();
                    // Statements
                })
                .onOpen((action) -> { // Defines the functionality that should occur when the page is opened
                    Page page = action.getPage();
                    EntityPlayerMP player = action.getPlayer();
                    // Statements
                })
                .build();

        UIManager.openUIForcefully((EntityPlayerMP) sender, gooeyPage);
```