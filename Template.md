## Template

A template contains the layout of buttons on the user interface.
This can contain many buttons in order to make a page interactive, and often provides convenience methods for quickly designing user interfaces.
Gooey 2.0 now provides several different interface types outside of chests.

![](https://i.imgur.com/l40MJFI.png)

## CraftingTableTemplate

An example of using a `CraftingTableTemplate` is:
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

        CraftingTableTemplate template = CraftingTableTemplate.builder()
                .fillGrid(dirt) // Fills the crafting grid with dirt button
                .setGrid(0, 0, emerald) // Applies dirt button to first row and first column in crafting grid
                .setResultItem(diamond) // Sets the resulting slot to diamond button
                .build();
```
This example will produce a template with the following results

![](https://i.imgur.com/VPpQ8Tn.png)

## DispenserTemplate

An example of using a `DispenserTemplate` is:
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

        DispenserTemplate template = DispenserTemplate.builder()
                .fill(dirt) // Fills all slots that are empty with dirt button
                .set(0, diamond) // Sets the first slot to diamond button
                .set(0, 1, emerald) // Sets the slot in first row and second column to emerald button
                .build();
```
This example will produce a template with the following results

![](https://i.imgur.com/UOwTk2x.png)

## HopperTemplate

An example of using a `HopperTemplate` is:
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

        HopperTemplate template = HopperTemplate.builder()
                .set(0, diamond)
                .set(1, emerald)
                .set(2, dirt)
                .build();
```
This example will produce a template with the following results

![](https://i.imgur.com/YbkbuHO.png)

## FurnaceTemplate

An example of using a `FurnaceTemplate` is:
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

        FurnaceTemplate template = FurnaceTemplate.builder()
                .inputMaterial(diamond)
                .outputMaterial(emerald)
                .fuel(dirt)
                .build();
```
This example will produce a template with the following results

![](https://i.imgur.com/rQAHcrk.png)