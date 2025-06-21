
## Properties
- `_piece` -> `ChessPiece`

The `ChessPiece` model that the View-Model stores. Storing it in the View-Model allows for easier interaction between the front-end and back-end logic when passing arguments for method parameters.

- `_image` -> `Bitmap`

This stores the .png file for the object, using the corresponding `ChessPiece`. This allows for directly overlaying a png of the chess piece to the chess board grid.

## Constructors 

Both constructors use the `ChessPiece` object provided to generate a URI link using the `GetURIForPiece` Function.

## Functions

- `GetURIForPiece(ChessPiece piece)` returns `string` 

Uses a simple switch statement to generate a URI path to the avalonia resource for the chess piece type. The returned string can be used to create a URI object, which can then be opened by the `AssetLoader` class to generate a valid bitmap.

