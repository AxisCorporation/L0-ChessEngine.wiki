## `Enum PieceType`
This file contains the code for the `enum PieceType` which describes the Piece types using binary operations. We are using a 6-Bit Binary number to represent any Piece type, the first three bits represent the Piece and the last two represent the Colour. So, for example:

- `0  = 00 000` -> An Empty Space
- `1  = 00 001` -> A Pawn with No Colour
- `9  = 01 001` -> A White Pawn
- `20 = 10 100` -> A Black Rook

And so on. Every value in the Enum represents a number, like: Empty = 0, Pawn = 1, Knight = 2, Bishop = 3, White = 8, etc. 

This allows us to use Binary Operations to check for various Piece Types and for different assignments. For example, in order to put a chess piece type as Black Rook you could put: `type = PieceType.Rook | PieceType.Black` which would give you the number 20 in denary that represents the Black Rook in our implementation.