## Template

A template contains the layout of buttons on the user interface.
This can contain many buttons in order to make a page interactive, and often provides convenience methods for quickly designing user interfaces.
Gooey 2.0 now provides several different interface types outside of chests.


## ChestTemplate

An example of using `ChestTemplate` is:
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

		ChestTemplate template = ChestTemplate.builder(6) // Defines a chest template with 6 rows
				.set(0, 0, diamond) // Sets a diamond button in the first row, first column of chest
				.row(1, emerald) // Fills the entire second row with the emerald button
				.fill(dirt) // Fills any empty slots in the chest with dirt button
				.build();
```
This example will produce a template with the following results

![](https://i.imgur.com/7iqt2Vz.png)

## BrewingStandTemplate

An example of using a `BrewingStandTemplate` is:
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

		BrewingStandTemplate template = BrewingStandTemplate.builder()
				.bottles(dirt) // Applies dirt button to all bottle slots
				.bottle(0, diamond) // Applies diamond button to first bottle slot
				.ingredient(emerald) // Applies emerald button to ingredient slot
                                .fuel(diamond) // Applies diamond button to fuel slot
				.build();
```
This example will produce a template with the following results

![](https://i.imgur.com/cvZmRm8.png)

## CraftingTableTemplate

An example of using a `BrewingStandTemplate` is:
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

        GooeyPage page = GooeyPage.builder()
                .template(template)
                .build();
```
This example will produce a template with the following results

![](https://i.imgur.com/VPpQ8Tn.png)