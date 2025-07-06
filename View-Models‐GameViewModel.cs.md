## Properties
* `GridPieces` -> `ObservableCollection<ChessPieceViewModel>`

A 1D observable collection representation of the grid from the `ChessBoard` class. This collection will be updated every move to ensure it is synced with the back-end model.

* `Board` -> `ChessBoard`

The `ChessBoard` object that is connected to the View-Model. 

## Events
* `OnBoardChanged` -> `Action?`

Invoked whenever elements of `GridPieces` are updated. The View will subscribe to this event to allow syncing.

## Constructor
* 1 Constructor - Loads all pieces from the `ChessBoard`'s `Grid` property to the `GridPieces` property.