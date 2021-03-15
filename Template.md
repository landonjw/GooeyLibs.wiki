## Template

A template contains the layout of buttons on the user interface.
This can contain many buttons in order to make a page interactive, and often provides convenience methods for quickly designing user interfaces.
Gooey 2.0 now provides several different interface types outside of chests.


## ChestTemplate

This is a template that is used for chests.
An example of using `ChestTemplate` is:
```java
Button diamond = Button.builder()
    .display(new ItemStack(Items.DIAMOND))
    .build();

Button emerald = Button.builder()
    .display(new ItemStack(Items.EMERALD))
    .build();

Button dirt = Button.builder()
    .display(new ItemStack(Items.DIRT))
    .build();

Template template = ChestTemplate.builder(6) // Defines a chest template with 6 rows
    .set(0, 0, diamond) // Sets a diamond button in the first row, first column of chest
    .row(1, emerald) // Fills the entire second row with the emerald button
    .fill(dirt) // Fills any empty slots in the chest with dirt button
    .build();
```
This example will produce a template with the following results

![](https://i.imgur.com/FpJGIbv.png)