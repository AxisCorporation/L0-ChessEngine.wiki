This file contain code for **Chess Board View**. It contains **XML** code in **ChessBoardView.axaml** that displays the Chess Board on the main window and **Code-Behind** in **ChessBoardView.axaml.cs** which contains the logic behind the chess board.

[XML](https://github.com/AxisCorporation/L0-ChessEngine/blob/main/Views/ChessBoardView.axaml)

[Code-Behind](https://github.com/AxisCorporation/L0-ChessEngine/blob/main/Views/ChessBoardView.axaml.cs)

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

`DataContext = _chessBoardVM`:Sets the DataContext to the ViewModel for data binding.

`Loaded += (s, e) => { ... }`: This attaches an event handler to the `Loaded` event of the window which runs once when the window is done loading.

`CreateChessBoardUI()`: This function creates the UI elements.
This Function:
* Iterates through all 64 positions on the grid and determines whether this position should be light or dark and assigns colors accordingly(`Brushes.Wheat` or `Brushes.SaddleBrown`).
* A grid UI is created for that square and its background is set to the color that is determined.
* The square is then added to visiual grid after positioning at the correct row and coloumn.
