Welcome! To the Home Page of the L-0 Chess Engine Wiki. This is where all the documentation regarding this Project will be recorded.

In this page, I'll explain the purpose of each file/folder, as well as our code structure, so you have a better idea of the purpose of each component in our code.
***

## The MVVM Pattern

Our project uses the Avalonia framework, which allows us to implement the MVVM Development Paradigm. MVVM stands for Model-View-ViewModel. This approach allows us to keep our code organized and easily scaleable, as well as unit tests for our code. There are three main parts to this approach, though more can be added according to our needs.

## Model

A model is straightforward, this is a class that holds your data, whether its strings, ints, or other data types.

## View Model

The view model is what contributes the most complexity to our UI. You can think of it as a UI wrapper for our model. This is where our event handlers and other logic for manipulating our data are implemented. 

## View

The view, which is often written as a MainWindow class, is what is responsible for generating our UI elements taken from the View Model. While the code for this is as short as two lines, the majority of work done is done in the .axaml file. The axaml file is sort of analogous to HTML. While it is not code, this is what gives the instructions for how to generate, align, and animate our UI elements, tying it with the event handlers and functions written in the View Model.

> While I won't give examples of how to implement these components, you can find documentation and examples for it on the Avalonia website, and hopefully this makes the documentation easier to absorb.
***

## File Structure


|  
| - Assets: Art, 2D Models, SFX  
|  
| - Models: See Above  
|  
| - View Models: See Above  
|  
| - Views: See Above  
|  
| - Docs: Any othe additional documentations not found in the WiKi, like UML Class diagrams.  
|  
| - Program.cs  
| - App.axaml  
| - MainWindow.axaml.cs  
|  
\-
***


