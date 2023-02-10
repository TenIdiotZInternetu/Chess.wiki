### [Chess](Chess.md 'Chess')

## Board Class

Represents status of each square on the Board. Is Responsible for Piece movement.

```csharp
public static class Board
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; Board

| Properties | |
| :--- | :--- |
| [Pieces](Chess.Board.Pieces.md 'Chess.Board.Pieces') | Gets the Board as a 2D array of Pieces |

| Methods | |
| :--- | :--- |
| [GetPiece(int, int)](Chess.Board.GetPiece(int,int).md 'Chess.Board.GetPiece(int, int)') | Returns the piece at the given position on the board |
| [GetPiece(Vector2)](Chess.Board.GetPiece(System.Numerics.Vector2).md 'Chess.Board.GetPiece(System.Numerics.Vector2)') | Returns the piece at the given position on the board |
| [IsPieceOppositeColor(Piece, Vector2)](Chess.Board.IsPieceOppositeColor(Chess.Piece,System.Numerics.Vector2).md 'Chess.Board.IsPieceOppositeColor(Chess.Piece, System.Numerics.Vector2)') | Checks if the square on the given position is occupied by a Piece of opposite color. |
| [IsSquareFree(Vector2)](Chess.Board.IsSquareFree(System.Numerics.Vector2).md 'Chess.Board.IsSquareFree(System.Numerics.Vector2)') | Checks if the square on the given position is occupied by any Piece |
| [IsSquareOutOfBounds(int, int)](Chess.Board.IsSquareOutOfBounds(int,int).md 'Chess.Board.IsSquareOutOfBounds(int, int)') | Checks if the given coordinates are a valid square within the board. |
| [IsSquareOutOfBounds(Vector2)](Chess.Board.IsSquareOutOfBounds(System.Numerics.Vector2).md 'Chess.Board.IsSquareOutOfBounds(System.Numerics.Vector2)') | Checks if the given coordinates are a valid square within the board. |
| [NormalizeBoard()](Chess.Board.NormalizeBoard().md 'Chess.Board.NormalizeBoard()') | Converts board to string representation, where first 8 characters are the eight rank,<br/>last 8 characters are the first rank.<br/>Each character represents a piece,<br/>0 represents empty square |
| [PickPiece(Piece)](Chess.Board.PickPiece(Chess.Piece).md 'Chess.Board.PickPiece(Chess.Piece)') | Draws all legal moves of the Piece at the given position.<br/>The Piece is expected to move to one of the drawn squares. |
| [PickPiece(int, int)](Chess.Board.PickPiece(int,int).md 'Chess.Board.PickPiece(int, int)') | Draws all legal moves of the Piece at the given position.<br/>The Piece is expected to move to one of the drawn squares. |
| [PutPiece(Piece)](Chess.Board.PutPiece(Chess.Piece).md 'Chess.Board.PutPiece(Chess.Piece)') | Places Piece on the board with position given by the Position property of the Piece.<br/>Piece is removed from its previous position.<br/>Any Piece previously occupying the square is removed from the game. |
| [RemovePiece(int, int)](Chess.Board.RemovePiece(int,int).md 'Chess.Board.RemovePiece(int, int)') | Removes Piece from the given square. |
| [RemovePiece(Vector2)](Chess.Board.RemovePiece(System.Numerics.Vector2).md 'Chess.Board.RemovePiece(System.Numerics.Vector2)') | Removes Piece from the given square. |
| [SetDefaultPiecePositions()](Chess.Board.SetDefaultPiecePositions().md 'Chess.Board.SetDefaultPiecePositions()') | Initiates all Pieces and puts them on the board in their starting positions. |

### [Chess](Chess.md 'Chess').[Board](Chess.Board.md 'Chess.Board')

## Board.GetPiece(int, int) Method

Returns the piece at the given position on the board

```csharp
public static Chess.Piece GetPiece(int x, int y);
```
#### Parameters

<a name='Chess.Board.GetPiece(int,int).x'></a>

`x` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')

File (Column) of the Piece

<a name='Chess.Board.GetPiece(int,int).y'></a>

`y` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')

Rank (Row) of the Piece

#### Returns
[Piece](Chess.Piece.md 'Chess.Piece')  
The piece at given position

### [Chess](Chess.md 'Chess').[Board](Chess.Board.md 'Chess.Board')

## Board.GetPiece(Vector2) Method

Returns the piece at the given position on the board

```csharp
public static Chess.Piece GetPiece(System.Numerics.Vector2 position);
```
#### Parameters

<a name='Chess.Board.GetPiece(System.Numerics.Vector2).position'></a>

`position` [System.Numerics.Vector2](https://docs.microsoft.com/en-us/dotnet/api/System.Numerics.Vector2 'System.Numerics.Vector2')

Coordinate vector with file and rank of the Piece

#### Returns
[Piece](Chess.Piece.md 'Chess.Piece')  
The piece at given position


### [Chess](Chess.md 'Chess').[Board](Chess.Board.md 'Chess.Board')

## Board.GetPiece(int, int) Method

Returns the piece at the given position on the board

```csharp
public static Chess.Piece GetPiece(int x, int y);
```
#### Parameters

<a name='Chess.Board.GetPiece(int,int).x'></a>

`x` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')

File (Column) of the Piece

<a name='Chess.Board.GetPiece(int,int).y'></a>

`y` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')

Rank (Row) of the Piece

#### Returns
[Piece](Chess.Piece.md 'Chess.Piece')  
The piece at given position

### [Chess](Chess.md 'Chess').[Board](Chess.Board.md 'Chess.Board')

## Board.IsSquareOutOfBounds(int, int) Method

Checks if the given coordinates are a valid square within the board.

```csharp
public static bool IsSquareOutOfBounds(int x, int y);
```
#### Parameters

<a name='Chess.Board.IsSquareOutOfBounds(int,int).x'></a>

`x` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')

File (Column) of the square

<a name='Chess.Board.IsSquareOutOfBounds(int,int).y'></a>

`y` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')

Rank (Row) of the square

#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
True if the square doesn't lie on the Board

### [Chess](Chess.md 'Chess').[Board](Chess.Board.md 'Chess.Board')

## Board.IsSquareFree(Vector2) Method

Checks if the square on the given position is occupied by any Piece

```csharp
public static bool IsSquareFree(System.Numerics.Vector2 position);
```
#### Parameters

<a name='Chess.Board.IsSquareFree(System.Numerics.Vector2).position'></a>

`position` [System.Numerics.Vector2](https://docs.microsoft.com/en-us/dotnet/api/System.Numerics.Vector2 'System.Numerics.Vector2')

Coordinate vector with file and rank of the square

#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
True if the square isn't occupied by any Piece

### [Chess](Chess.md 'Chess').[Board](Chess.Board.md 'Chess.Board')

## Board.IsPieceOppositeColor(Piece, Vector2) Method

Checks if the square on the given position is occupied by a Piece of opposite color.

```csharp
public static bool IsPieceOppositeColor(Chess.Piece attacker, System.Numerics.Vector2 position);
```
#### Parameters

<a name='Chess.Board.IsPieceOppositeColor(Chess.Piece,System.Numerics.Vector2).attacker'></a>

`attacker` [Piece](Chess.Piece.md 'Chess.Piece')

The Piece of which color should be opposite to the given square

<a name='Chess.Board.IsPieceOppositeColor(Chess.Piece,System.Numerics.Vector2).position'></a>

`position` [System.Numerics.Vector2](https://docs.microsoft.com/en-us/dotnet/api/System.Numerics.Vector2 'System.Numerics.Vector2')

Coordinate vector with file and rank of the square

#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
True if the Piece at given position is of opposite color to the attacker