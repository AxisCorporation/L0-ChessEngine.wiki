This File contains the code that represents our main menu as a [Avalonia UserControl](https://docs.avaloniaui.net/docs/reference/controls/usercontrol).

## XML
Currently just contains a Stack Panel with a Button as follows:
```
<StackPanel>
    <Button VerticalAlignment="Center" HorizontalAlignment="Center" Click="PlayGame">Play</Button>                
</StackPanel>
```

The Button is binded with the `PlayGame` function.

## Code-Behind

The Property `public MainWindow? MainWindow { get; set; }` is used to make a reference towards our [Main Window](Views---MainWindow.axaml) where everything will be displayed. The constructor takes a `MainWindow` object as a parameter and sets it as our Main Window.

### Functions
- `PlayGame`: The functions makes a new [Chess Board View](Views---ChessBoardViews.axaml) and sets it as the content for our Main Window.