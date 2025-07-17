## Properties
* `IsValid` -> `IsValidMove()` (`bool`)

This calls the function that validates the move represented by the object.

* `IsEnPassant` -> `bool`

Indicates whether the move is an En Passant move, which is needed to indicate to the `ChessBoard` object to carry out additional logic to find out which piece to capture on the board once this move has been executed.

* `IsCastling : bool`
  * This is set to `true` inside `IsValidKingMove()` if castling is successfully validated.

* `InitPiece` -> `ChessPiece`

The starting coordinate or square for the move.

* `DestPiece` -> `ChessPiece`

The destination coordinate or square for the move.

## Validation Map

* `public static Dictionary<PieceType, Func<Move, bool>> ValidationMap`

The core component of this class. This is used to map each chess piece (i.e Pawn, Rook, etc) to its corresponding validation check. `PieceType.Pawn` will be mapped as the key to `IsValidPawnMove()`, and so on. This design was preferred over using simple `if-else` statements.  

## Constructors
* `public Move(ChessPiece InitPiece, ChessPiece DestPiece)`

* `static Move()`

This is used to intialize the `ValidationMap` dictionary, mapping each key to its corresponding function.

## Functions

* `IsValidGenericMove(Move move)`:

This validates a set of rules that all pieces must follow, and as such, every other validation function first calls this. This returns `false` if:
1. The initial and destination coordinates are the same
2. The targeted destination is a square that contains a piece of the same color as the piece trying to move

* `IsValidKingMove(Move move)`: Validates standard king moves and castling.
  * Standard King Movement:
    * King may move 1 square in any direction (horizontal, vertical, diagonal).
    * Requires `IsValidGenericMove()` to pass:
      * Cannot stay in place.
      * Cannot capture its own color.
  * Castling Logic: If attempting a 2-square horizontal move, this triggers castling evaluation.
    * Conditions for castling:
      * King has not moved.
      * Rook exists at the expected square(original spots), hasn’t moved, and is the same color.
      * The path between the rook and the king is empty.
      * King is not currently in check.
      * None of the squares that the king passes through are under attack.
    * If they all pass:
      * `move.IsCastling `is set to `true`.
      * and function returns `true`.
      



  