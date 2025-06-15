# Disclaimer: Page Under Construction

This file contains the code for the following:
- [The Enum Piece Type](#Enum-PieceType)
- The Class Chess Piece

## `Enum PieceType`

Now, if you are unaware of what an enum is, please refer [here](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/enum). The `enum PieceType` aims to use a 6-Bit Binary number to represent any Piece type, the first three bits represent the Piece itself and the last two represent the Colour. Though the values in code can be written in both binary or the denary that represents it, I have choosen to write it in denary: every value in the Enum represents a number, like - Empty = 0, Pawn = 1, Knight = 2, Bishop = 3, White = 8, etc, and these will correpond to their respective binary representations.

What this allows us to do is that we can use Binary Operations, like the *OR* operation, to very convinently and easily assign the Type of a Chess Piece. For example, let's say we want to represent a White Pawn. In order to do this we will

<div align="center">
<pre>
   00 001
OR 01 000
---------
   01 001
</pre>
</div>

So, for example:

- `0  = 00 000` -> An Empty Space
- `1  = 00 001` -> A Pawn with No Colour
- `9  = 01 001` -> A White Pawn
- `20 = 10 100` -> A Black Rook 

This allows us to use Binary Operations to check for various Piece Types and for different assignments. For example, in order to put a chess piece type as Black Rook you could put: `type = PieceType.Rook | PieceType.Black` which would give you the number 20 in denary that represents the Black Rook in our implementation.