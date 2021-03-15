## Button
A button represents an item on the page, and can have behavior that will be invoked when the button is clicked.
These can be reused several times on several different pages, and is encouraged to do so.


## ButtonAction
A button action is instantiated any time a button is clicked in a Gooey interface. This provides context to button's `onClick` methods.
An example use of ButtonAction is
```java
Button button = GooeyButton.builder()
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
```java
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
An example of creating and using a `InventoryListenerButton` is:
```java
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


## RateLimitedButton
A button that decorates another `Button` to allow for enforcing rate limits. If the page is shared, this rate limit is shared among both users.
An example of creating a `RateLimitedButton` is:
```java
Button base = GooeyButton.builder()
    .display(new ItemStack(Items.DIAMOND))
    .onClick(() -> System.out.println("Hello"))
    .build();
RateLimitedButton button = RateLimitedButton.builder()
    .button(base)
    .limit(3)
    .interval(10, TimeUnit.SECONDS)
    .build();
```
In this example, when the rate limited button is clicked it will print "Hello". This button will only allow for "Hello" to be printed 3 times every 10 seconds. If it is pressed more than 3 times, it will not execute the code.

## Custom Buttons
You are able to implement custom buttons through the use of `ButtonBase`. This allows for storing any additional state and behaviour on the button itself and prevents any complex cases with the functional use of the API. An example of implementing this class is:
```java
public class ExampleButton extends ButtonBase {

    private boolean active;

    protected ExampleButton() {
        super(new ItemStack(Items.DIAMOND));
    }

    @Override
    public void onClick(@Nonnull ButtonAction action) {
        if(active) {
            setDisplay(new ItemStack(Items.DIAMOND));
        }
        else{
            setDisplay(new ItemStack(Items.EMERALD));
        }
        active = !active;
    }

}
```
In this example, the button will change items depending on internal state, whenever it is clicked. 
This button can then be added to templates of any type.