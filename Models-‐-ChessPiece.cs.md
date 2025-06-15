## File Content

This file contains the code for the following:
- [The Enum Piece Type](#Enum-PieceType)
- [The Class Chess Piece](#Class-ChessPiece)

## `Enum PieceType`

Now, if you are unaware of what an enum is, please refer [here](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/enum). The `enum PieceType` aims to use a 6-Bit Binary number to represent any Piece type, the first three bits represent the Piece itself and the last two represent the Colour. Though the values in code can be written in both binary or the denary that represents it, I have choosen to write it in denary: every value in the Enum represents a number, like - Empty = 0, Pawn = 1, Knight = 2, Bishop = 3, White = 8, etc, and these will correpond to their respective binary representations.

What this allows us to do is that we can use Binary Operations, like the *OR* operation, to very convinently and easily assign the Type of a Chess Piece. For example, let's say we want to represent a White Pawn. In order to do this we will take take the value of a Pawn from the enum using `PieceType.Pawn` and we will take the value for the Colour White usiing `PieceType.White` and perform the BitWise **OR** operation, this will give us the resulting value for a White Pawn.

<div align="center">
<pre>
   00 001 -> Value for a Pawn = 1
OR 01 000 -> Value for White = 8
---------
   01 001 -> Value for a White Pawn = 9
</pre>
</div>

Further Examples:

- `0  = 00 000` -> An Empty Space
- `1  = 00 001` -> A Pawn with No Colour
- `9  = 01 001` -> A White Pawn
- `20 = 10 100` -> A Black Rook 

This allows us to check for various Piece Types and for different assignments. In order to put a chess piece type as Black Rook you could put: `type = PieceType.Rook | PieceType.Black` which would give you the number 20 in denary that represents the Black Rook in our implementation.

## `Class ChessPiece`

This is the class the represents our Chess Piece, it contains two auto implemented *Properties* and two *constructors* right now.

### Properties

The two Properties are:

- `public PieceType Type`
- ` public bool IsWhite`

`Type` uses the Enum implementation above to indicate the Type of the Piece.

`IsWhite` is a get only property that uses Bit Operations to automatically check if the Colour is white. By using the **AND** operation we can check for the Colour of any piece. Let's say we have a White Rook, this is how the logic would look like.

<div align="center">
<pre>
    01 100 -> Value for a White Rook= 12
AND 01 000 -> Value for White = 8
---------
    01 000 -> Value for a White Pawn = 8
</pre>
</div>

So `if (myChessPiece.Type & PieceType.White == PieceType.White) Console.WriteLine("The Piece is White!");` and hence we can use similar operations to check for Colour and Type.

### Constructors

The default constructor makes a ChessPiece object with a White Pawn as its Type, and the parametrized constructor takes an PieceType enum value as its parameter and assigns it to its Type.