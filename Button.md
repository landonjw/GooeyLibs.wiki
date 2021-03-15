## Button
A button represents an item on the page, and can have behavior that will be invoked when the button is clicked.
These can be reused several times on several different pages, and is encouraged to do so.

## GooeyButton
The base button implementation in GooeyLibs.
An example of the creation of a button is:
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

## Button Types

There are four types of buttons implemented. The type of a button can be defined by `type(ButtonType type)` in the button builder.

The types are as follows
* Standard: This is the most common button type, and offers no additional functionality.
* PreviousPage: If this button is on a page that has a previous page linked to it, the button will open the previous page when clicked.
* NextPage: If this button is on a page that has a next page linked to it, the button will open the next page when clicked.
* PageInfo: If this button has any `Page` placeholders in the title, they will be replaced with the respective placeholder values.

## ButtonAction

This is created any time a button is clicked, and stores information about the action taking place. This can be used in the `onClick` method in the button builder. This allows you to grab the button being clicked, the player clicking the button, and the type of click being used.

An example of this is:
```
Button button = Button.builder()
        .item(new ItemStack(Items.DIAMOND))
        .displayName("Hello")
        .lore(Arrays.asList("Line 1", "Line 2"))
        .onClick((action) -> {
            if(action.getClickType() == ClickType.CLONE){
                action.getPlayer().sendMessage(new TextComponentString("Clone click"));
            }
        })
        .build();
```
This will only send a message to the player who clicked the button if they use a clone click (middle mouse).
