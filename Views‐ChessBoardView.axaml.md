This file contain code for **Chess Board View**. It contains **XML** code in **ChessBoardView.axaml** that displays the Chess Board on the main window and **Code-Behind** in **ChessBoardView.axaml.cs** which contains the logic behind the chess board.

**XML**
***
`<Grid Margin="10">`

`<Grid.RowDefinitions>`

`<RowDefinition Height="Auto"/>`

`<RowDefinition Height="*"/>`

`</Grid.RowDefinitions>`

Creates a Grid layout container as the root element of the window content, with a 10-pixel margin on all sides.Defines two rows in the grid:
* First row with **Auto** height (sized to fit its content)
* Second row with `*` height (takes up all remaining space)

`<TextBlock Grid.Row="0" Text="Chess Game" FontSize="24" HorizontalAlignment="Center" Margin="0,10,0,20"/>`

`<Viewbox Grid.Row="1" Stretch="Uniform" Margin="20">`

This creates a text block in the first row(0th row) and a viewbox in the second row. **Stretch="Uniform** Scales content uniformly(in the viewbox).
 A grid named "ChessBoardGrid" is created in the viewbox. That defines 8 rows and 8 columns of equal heights and widths. `*` means that they share the available space. 
**Code-Behind**
***
`_chessBoardVM`: The View Model for the Chess Board.
`_chessBoardGrid`: A nullable reference to the Grid that will contain the chess board UI. 
