# Properties
*  `Grid`: A two-dimensional array representing the 8x8 chessboard. Each element in the array holds an implemented IChessPiece object(either a chess piece or an empty piece), representing the piece at the specific square on the board.

* Type: `IChessPiece[,]`(array of chess pieces)

* `IsCheck`: A boolean flag that shows whether the current player is in check. Initialized to false by default. Used in move validation. 

* `IsCheckMate`:A ': A boolean flag that shows whether the current player is in checkmate. Initialized to false by default.

# Fields
* `DefaultFen`: Stores the standard Forsyth-Edwards Notation (FEN) string representing the default starting position of a chess game. Used inside `ResetBoard()` and `ReadFEN` methods to initialize the board.

`private const string DefaultFEN = "rnbqkbnr/pppppppp/8/8/8/8/PPPPPPPP/RNBQKBNR";`

* FEN Meaning:

  * First row (`rnbqkbnr`) — Black back rank

  * Second row (`pppppppp`) — Black pawns

  * Middle rows (`8/8/8/8`) — empty squares

  * Seventh row (`PPPPPPPP`) — White pawns

  * Eighth row (`RNBQKBNR)` — White back rank

# Constructer

* ChessBoard(): Initializes a new instance of the ChessBoard class.
  * Creates an empty 8x8 chessboard array(`Grid`).
  * Sets `IsCheck` and `IsCheckMate` to false.
  * Populates the board into the initial state by calling the `ResetBoard`() method.

# Methods
* `MakeMove(Move move)`:
  * If `move.IsCastling` is `true`, it delegates to `HandleCastling`.
  * Also Handles:
    * Pawn Promotion
    * En passant
    * General piece updates

* `HandleCastling(Move move)`:
  * Performs rook and king movement during castling
  *Moves:
  *King two squares in either the kingside or queenside for castling.
   * Moves the rook to the appropriate square based on the king's movement and the original king position.
   * Sets `HasMoved = true` for both king and rook.

* `WouldCauseCheck(Move move)`:
  * Simulates the result of a move and determines whether the player's king would be in check.
    * Temporarily applies the move.
    * Calls `CheckScan()` to evaluate whether the king is now in check.
    * Restores the original state of the board.
    * Returns `true` if the move exposes the king to check.

* `ResetBoard()`: Calls `ReadFEN` and uses `DefaultFEN` for its parameter to initialize/reset the board.

* `ReadFEN(string fen)`: Parses a Forsyth-Edwards Notation (FEN) string to set up the chessboard accordingly.
   * Parameter:
     * Takes a variable fen of type string in a valid FEN format.
   * Returns: 
     * `true` if the FEN string was successfully parsed and the board was updated.
     * `false` if the FEN string was invalid or could not be parsed.
   * Behavior:
     * Splits the FEN string into rows.
     * Processes each row:
       * If a character is a digit, it represents empty squares.
       * If a character is a letter, it represents a specific piece (uppercase = white, lowercase = black).
     * Fills the `Grid` array accordingly.
     * If the FEN string is not in the proper format (wrong number of rows, invalid characters), returns `false`.
* used to populate the `Grid` array based on the fen string parameter provided to it.







