# Properties:
*  `Grid`: A two-dimensional array representing the 8x8 chessboard. Each element in the array holds an implemented IChessPiece object(either a chess piece or an empty piece), representing the piece at the specific square on the board.

* Type: `IChessPiece[,]`(array of chess pieces)

***
* `IsCheck`: A boolean flag that shows whether the current player is in check. Initialized to false by default. 

***

* `IsCheckMate`:A boolean flag that shows whether the current player is in checkmate. Initialized to false by default.

***
# Fields:
* `DefaultFen`: Stores the standard Forsyth-Edwards Notation (FEN) string representing the default starting position of a chess game. Used inside ResetBoard() and ReadFEN methods to initialize the board.

`private const string DefaultFEN = "rnbqkbnr/pppppppp/8/8/8/8/PPPPPPPP/RNBQKBNR";`

* FEN Meaning:

  * First row (`rnbqkbnr`) — Black back rank

  * Second row (`pppppppp`) — Black pawns

  * Middle rows (`8/8/8/8`) — empty squares

  * Seventh row (`PPPPPPPP`) — White pawns

  * Eighth row (`RNBQKBNR)` — White back rank

***
# Constructer:

* ChessBoard(): Initializes a new instance of the ChessBoard class.
  * Creates an empty 8x8 chessboard array(`Grid`).
  * Sets `IsCheck` and `IsCheckMate` to false.
  * Populates the board into initial state by calling `ResetBoard`() method.

# Methods:


