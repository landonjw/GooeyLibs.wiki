## Template

A template is contains the overall layout of the user interface that is displayed on a page.
This can contain many buttons in order to make a page interactive.

The builder for a template hosts many useful methods for creating designs easily and effectively.

An example of a template is:
```
Button dirtButton = Button.of(new ItemStack(Blocks.DIRT));
Button diamondButton = Button.of(new ItemStack(Items.DIAMOND));

Template template = Template.builder(3)
        .row(0, dirtButton)
        .row(1, diamondButton)
        .row(2, dirtButton)
        .build();
```
![Picture with result of template code.](https://i.imgur.com/N76sGov.png)

This will set the first and third rows to the dirt button, and the second row to the diamond button. 

## Template Builder

In the builder you have the following methods for changing the display of the template:
* `set(int row, int column, Button button)`

    This will set the slot at row and column to a button.

* `row(int row, Button button)` Fills an entire row with a button.
    
    * `row(0, Button.of(new ItemStack(Items.Dirt)))` will produce the result below:
    
        ![Picture with result of row code](https://i.imgur.com/Bu7V3jP.png)
* `column(int column, Button button)` Fills an entire column with a button.

    * `column(0, Button.of(new ItemStack(Items.Dirt)))` will produce the result below:
        
        ![Picture with result of column code](https://i.imgur.com/gdru73M.png)
* `line(LineType lineType, int startRow, int startColumn, int length, Button button)` Creates a line with a button.
    * If the line type is Vertical, it will go from top to bottom. If the line type 
    is horizontal, it will go from left to right.
    * `line(LineType.Horizontal, 0, 0, 4, Button.of(new ItemStack(Items.Dirt)))` will produce the result below:

        ![Picture with result of line code](https://i.imgur.com/eiyQecY.png)
* `square(int startRow, int startColumn, int size, Button button)` Fills a square with a button.
    * `square(0, 0, 3, Button.of(new ItemStack(Items.Dirt)))` will produce the result below:

        ![Picture with result of square code](https://i.imgur.com/8o2w4eU.png)
* `rectangle(int startRow, int startColumn, int length, int width, Button button)` Fills a rectangle with a button.
    * `rectangle(int 0, int 0, int 2, 4, Button.of(new ItemStack(Items.Dirt)))` will produce the result below:

        ![Picture with result of rectangle code](https://i.imgur.com/c9Hg78U.png)
* `border(int startRow, int startColumn, int length, int width, Button button)` Creates a border with a button.
    * ` border(0, 0, 3, 9, Button.of(new ItemStack(Items.Dirt)))` will produce the result below:

        ![Picture with result of border code](https://i.imgur.com/D6yyURE.png)
* `fill(Button button)` Fills any empty slots on the template with a button.
    * `fill(Button.of(new ItemStack(Items.Dirt)))` will produce the result below:

        ![Picture with result of fill code](https://i.imgur.com/smuq1ds.png)