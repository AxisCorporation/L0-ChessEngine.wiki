In this page, I'll explain the purpose of each file/folder, as well as our code structure, so you have a better idea of the purpose of each component in our code.
***

### Code Structure and the MVVM Pattern
Our project uses the Avalonia framework, which allows us to implement the MVVM Pattern. MVVM stands for Model-View-ViewModel. This approach allows us to keep our code organized and easily scaleable, as we want to switch scenes from the main menu to the chess game, and vice versa, as an example. 

I'll explain each component of this pattern:
* Model

A model is straightforward, this is a class that holds your data, whether its strings, ints, or other data types.

* View Model

The view model is what contributes the most complexity to our UI. You can think of it as a UI wrapper for our model. This is where our event handlers and other logic for manipulating our data are implemented. 

* View

The view, which is often written as a MainWindow class, is what is responsible for generating our UI elements taken from the View Model. While the code for this is as short as two lines, the majority of work done is done in the .axaml file. The axaml file is sort of analogous to HTML. While it is not code, this is what gives the instructions for how to generate, align, and animate our UI elements, tying it with the event handlers and functions written in the View Model.

> While I won't give examples of how to implement these components, you can find documentation and examples for it on the Avalonia website, and hopefully this makes the documentation easier to absorb.
***
### Folders
* Assets

Art, 2D Models, SFX

* Models, View Models, and Views

Self explanatory, see above

* Docs

This is for Github related permissions - feel free to ignore

* Bin

Stands for binaries, your project will manage these automatically - feel free to ignore
***
### Files

* Program.cs

The entry point for our program, although no coding will be done here

* App.axaml.cs

The initialization of our app, no coding will be done here

* MainWindow.axaml.cs

The "view" portion of our MVVM, see _Code Structure and the MVVM Pattern_ above.


