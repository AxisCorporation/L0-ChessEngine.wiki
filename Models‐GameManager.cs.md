* The `GameManager` class handles game flow control in the chess engine. It manages whether a game is active, whose turn it is, and communicates with the `ChessBoard` instance to reset or initialize the board for gameplay.

***

# Properties
* `public ChessBoard Board { get; set; }`:
  * Initializes the `ChessBoard` instance to reset or access the game board.

***

* `bool IsWhiteTurn:`
  * Switches between states to tracks whose turn it is. `true` for white and `false` for black.
  * **Default value**: `true`
  * **Access**:
    * `get`: public
    * `set`: private

***

* `public bool GameRunning { get; private set; }`
  * Indicates whether a game is currently in progress.
  * **Default Value**: `false`
  * **Access**:
    * `get`: public
    * `set`: private

***
# Constructor
* `public GameManager()`:
  * Initializes a new game manager. Sets the chess board, sets the turn to white, and flags the game as not running.
    * Assigns a shared instance of the `ChessBoard`.
    * Sets `IsWhiteTurn = true`.
    * Sets `GameRunning = false`.

***
# Methods
* `bool StartGame()`:
  * Begins a new game
    * Calls `ResetBoard()` on the chess board to reset the board.
    * Sets `IsWhiteTurn = true`.
    * Sets `GameRunning = true`.
  * Returns `true` to indicate game has started.

***
* `bool EndGame()`:
  * Ends the current game and prevents further moves.
  * Returns `true` to indicate the game has been successfully ended.
  * Sets `GameRunning = false`.

***
* `void SwitchTurn()`:
  * Changes the active player's turn.
  * Toggles the `IsWhiteTurn` flag between `true` and `false`