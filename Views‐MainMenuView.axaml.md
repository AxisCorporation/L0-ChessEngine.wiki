This File contains the code that represents our main menu as a [Avalonia UserControl](https://docs.avaloniaui.net/docs/reference/controls/usercontrol).
#  **Overview**
 * A welcoming title.
 * Play toggle to show game setup.
 * Options for:
   * Game Mode: Local or AI
   * Time Controls: 5, 10, or 15 minutes
 * Credits and Quit button.

***

## **Layout:**
```
  UserControl 
    └── Border 
         └── Grid
            └── StackPanel (Main vertical layout)
                ├── Title
                ├── PlayToggle
                ├── GameModeOptions (StackPanel, hidden by default)
                │   ├── Game Mode (Local, AI)
                │   └── Time Control (5, 10, 15 minutes)
                ├── OtherOptions (Credits, Quit)
                └── BackButton (bottom-aligned)

```

***

##  **UI Elements:**
  * Title:
  `<TextBlock Text="♔L-0 Chess♚" FontSize="32" FontWeight="Bold" />`
  * Displays the game title in stylized form. Large, bold, centered, and bright

***

* `Button x:Name="PlayToggle"`:
 * Primary action to begin game configuration. Toggles visibility of GameModeOptions.
 * Styles:
   * Normal: Light tan (#FEEBC8)
   * Hover: Darker orange (#E6B07C)
   * Pressed: Burnt orange (#CC7A33)

***

* `GameModeOptions` (Initially Hidden):
  * Revealed when PlayToggle is clicked.
  * Game mode selections revealed.
    
    `<TextBlock Text="Game Mode" FontSize="28" FontWeight="Bold" />`

    * Buttons: 
     * `Button x:Name="LocalGame"`: Starts a local 2-player game.
     * `Button x:Name="AiGame"`: Starts a player vs AI game.
     * Same style for both as `PlayToggle`.
   * Time Control Selection:
    
     <TextBlock Text="Time Control" FontSize="28" FontWeight="Bold" />

   * Time Options(ToggleButtons):
    * 5, 10, 15 minute options.
    * All wired to `Click="TimeOptionSelected"` for selection handling
    * Uses` DoubleTransition` for fade-in animation (`Opacity`, `0.3s`, `QuadraticEaseInOut`)

***

* OtherOptions:
  * Credits Button:
    * (What it does is to come)
    * Same style as other buttons.
  * Quit Button:
    * Closes application
    * Same style as other buttons.
  * BackButton
    * Returns to the main menu from options.
    * Initially hidden (`IsVisible="False"`)
    * Same style as other buttons.

***

## General Styling and Interactivity:
```
 <Button.Styles>
    <Style Selector="Button:pointerover">
        <Setter Property="Background" Value="#E6B07C"/>
    </Style>`
    <Style Selector="Button:pressed">`
        <Setter Property="Background" Value="#CC7A33"/>
    </Style>
 </Button.Styles>
```

* Consistent in button design.
* (I hate myself after having to write all this)

***

# Code-Behind:
## Properties:
* The Property `public MainWindow? MainWindow { get; set; }` is used to make a reference towards our [Main Window](Views-‐-MainWindow.axaml) where everything will be displayed. The constructor takes a `MainWindow` object as a parameter and sets it as our Main Window.

***

*

## Functions:
*  `PlayGame`: The functions makes a new [Chess Board View](Views---ChessBoardViews.axaml) and sets it as the content for our Main Window.