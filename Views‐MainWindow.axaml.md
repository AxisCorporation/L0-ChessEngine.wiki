This File(s) contains the code for our **Main Window**. So the window that pops up when you first start the program starts here. The file contain `XML` code in `MainWindow.axaml`, which describes the layout of the window, and the `Code-Behind` in `MainWindow.axaml.cs`, which is the actual programming logic behind the window.

## XML

The only line of code that is of note here is:
```
<ContentControl x:Name="MainContent"></ContentControl>
```
The Content Control tag here is a acting as a place holder for any other content we want to display here. This approach essentially makes our main window like an empty canvas that we can paint over with anything else that we like. For example, we could have a main menu here, or our chess board to play an actual game.

## Code-Behind

In the constructor we make a `var menuView = new MainMenuView(this);` and we use the `SetMainContent(UserControl control) => MainContent.Content = control;` function to place our [MenuView](Views-‐-MainMenuView.axaml) variable to display in place of our place holder.