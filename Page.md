## Page

A page defines a user interface that can be sent to a player, and may have behavior when it is opened or closed.
Each page must have a specified template.
Pages can also be linked together, and with special buttons they can be connected easily.

An example of the creation of a page is:
```
Template template = Template.builder(3)
        .fill(Button.of(new ItemStack(Blocks.DIRT)))
        .build();

Page page = Page.builder()
        .title(TextFormatting.BLUE + "Example")
        .template(template)
        .onOpen(() -> doStuff())
        .onClose(() -> doMoreStuff())
        .build();
```
This will result in the page below, invoking `doStuff()` when the page is opened and `doMoreStuff()` when the page is closed.

![Result of the page code.](https://i.imgur.com/OA4Jr5g.png)

## Dynamic Pages

In the page builder, there is an option to define a dynamic content area and dynamic contents. When this is done, pages will automatically be created and linked together to fit the contents within the content area.

For example, if you had a list of 100 buttons in a list called `buttonList` and had the following page code:
```
Page page = Page.builder()
        .title(TextFormatting.GREEN + "Example")
        .template(template)
        .dynamicContentArea(0, 0, 1, 9)
        .dynamicContents(buttonList)
        .build();
```

12 pages would be created and linked together in order to fit all of the buttons within the content area.

**Warning:** If you do not have buttons with types NextPage and PreviousPage within the template, you will still not be able to access the linked pages. Do that to have fully functional linked pages.

## PageAction

This is created any time a page is opened or closed, and stores information about the action taking place. This can be used in the onOpen and onClose methods in the page builder. This allows you to grab the page being acted on, the player causing the action, and the type of action (open or close).

An example of this:
```
Page page = Page.builder()
        .title(TextFormatting.GREEN + "Example")
        .template(template)
        .onClose((action) -> action.getPage().openPage(action.getPlayer()))
        .build();
```
This will reopen the page again if the player tries to close the window.