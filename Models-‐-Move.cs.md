## Properties
* `IsValid` -> `IsValidMove()` (`bool`)

This calls the function that validates the move represented by the object.

* `IsEnPassant` -> `bool`

Indicates whether the move is an En Passant move, which is needed to indicate to the `ChessBoard` object to carry out additional logic to find out which piece to capture on the board once this move has been executed.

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

* `IsValidGenericMove(Move move)`

This validates a set of rules that all pieces must follow, and as such, every other validation function first calls this. This returns `false` if
1. If the initial and destination coordinates are the same
2. If the targeted destination is a square that contains a piece of the same color as the piece trying to move