### [Chess](Chess.md 'Chess')

## Pawn Class

Represents the Pawn Piece type

```csharp
public class Pawn : Chess.Piece
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [Piece](Chess.Piece.md 'Chess.Piece') &#129106; Pawn

| Constructors | |
| :--- | :--- |
| [Pawn(Player, int, int)](Chess.Pawn.Pawn(Chess.Player,int,int).md 'Chess.Pawn.Pawn(Chess.Player, int, int)') | Represents a single Piece on the Board |

## Pawn(Player, int, int) Constructor

Represents a single Piece on the Board

```csharp
public Pawn(Chess.Player owner, int xPosition, int yPosition);
```
#### Parameters

<a name='Chess.Pawn.Pawn(Chess.Player,int,int).owner'></a>

`owner` [Player](Chess.Player.md 'Chess.Player')

Player that controls this Piece

<a name='Chess.Pawn.Pawn(Chess.Player,int,int).xPosition'></a>

`xPosition` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')

File (column) this Piece starts at

<a name='Chess.Pawn.Pawn(Chess.Player,int,int).yPosition'></a>

`yPosition` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')

Rank (row) this Piece starts at

| Fields | |
| :--- | :--- |
| [_canBeEnPassant](Chess.Pawn._canBeEnPassant.md 'Chess.Pawn._canBeEnPassant') | True if the Pawn can be captured by en passant |
| [_moved](Chess.Pawn._moved.md 'Chess.Pawn._moved') | True if the Pawn has moved at least once during the game |
| [_yDirection](Chess.Pawn._yDirection.md 'Chess.Pawn._yDirection') | Vertical direction in which the Pawn can move |

## Pawn._canBeEnPassant Field

True if the Pawn can be captured by en passant

```csharp
private bool _canBeEnPassant;
```

#### Field Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')

## Pawn._moved Field

True if the Pawn has moved at least once during the game

```csharp
private bool _moved;
```

#### Field Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')

## Pawn._yDirection Field

Vertical direction in which the Pawn can move

```csharp
private readonly Vector2 _yDirection;
```

#### Field Value
[System.Numerics.Vector2](https://docs.microsoft.com/en-us/dotnet/api/System.Numerics.Vector2 'System.Numerics.Vector2')

| Properties | |
| :--- | :--- |
| [AttackedSquares](Chess.Pawn.AttackedSquares.md 'Chess.Pawn.AttackedSquares') | Squares on which an opponent's Piece can be captured (once present) by this Pawn |
| [Symbol](Chess.Pawn.Symbol.md 'Chess.Pawn.Symbol') | Character to be used when printing the Piece |

## Pawn.AttackedSquares Property

Squares on which an opponent's Piece can be captured (once present) by this Pawn

```csharp
public (System.Numerics.Vector2 DiagonalLeft,System.Numerics.Vector2 DiagonalRight) AttackedSquares { get; }
```

#### Property Value
[&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')[System.Numerics.Vector2](https://docs.microsoft.com/en-us/dotnet/api/System.Numerics.Vector2 'System.Numerics.Vector2')[,](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')[System.Numerics.Vector2](https://docs.microsoft.com/en-us/dotnet/api/System.Numerics.Vector2 'System.Numerics.Vector2')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')

## Pawn.Symbol Property

Character to be used when printing the Piece

```csharp
protected override string Symbol => "P";
```

#### Property Value
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

| Methods | |
| :--- | :--- |
| [CanCapture(Vector2)](Chess.Pawn.CanCapture(System.Numerics.Vector2).md 'Chess.Pawn.CanCapture(System.Numerics.Vector2)') | Checks if the Pawn can capture a Piece on the given square |
| [CanEnPassant(Vector2)](Chess.Pawn.CanEnPassant(System.Numerics.Vector2).md 'Chess.Pawn.CanEnPassant(System.Numerics.Vector2)') | Checks if the Pawn can capture an opponent's Pawn by en passant |
| [CheckForwardMove()](Chess.Pawn.CheckForwardMove().md 'Chess.Pawn.CheckForwardMove()') | Checks and adds legal move if the Pawn can move 1 square forward |
| [CheckForwardTwoMove()](Chess.Pawn.CheckForwardTwoMove().md 'Chess.Pawn.CheckForwardTwoMove()') | Checks and adds legal move if the Pawn can move 2 squares forward |
| [GetVision()](Chess.Pawn.GetVision().md 'Chess.Pawn.GetVision()') | Finds all squares this piece could move to if it didn't endanger the king |
| [Move(Vector2)](Chess.Pawn.Move(System.Numerics.Vector2).md 'Chess.Pawn.Move(System.Numerics.Vector2)') | Responsible for all property changes when the Piece is moved |
| [Promote()](Chess.Pawn.Promote().md 'Chess.Pawn.Promote()') | Asks the Player for a Piece to promote the Pawn to and replaces the Pawn with the new Piece |

## Pawn.CanCapture(Vector2) Method

Checks if the Pawn can capture a Piece on the given square

```csharp
private bool CanCapture(System.Numerics.Vector2 position);
```
#### Parameters

<a name='Chess.Pawn.CanCapture(System.Numerics.Vector2).position'></a>

`position` [System.Numerics.Vector2](https://docs.microsoft.com/en-us/dotnet/api/System.Numerics.Vector2 'System.Numerics.Vector2')

Coordinates of a square to be checked

#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
True if the Piece can be captured

## Pawn.CanEnPassant(Vector2) Method

Checks if the Pawn can capture an opponent's Pawn by en passant

```csharp
private bool CanEnPassant(System.Numerics.Vector2 targetPosition);
```
#### Parameters

<a name='Chess.Pawn.CanEnPassant(System.Numerics.Vector2).targetPosition'></a>

`targetPosition` [System.Numerics.Vector2](https://docs.microsoft.com/en-us/dotnet/api/System.Numerics.Vector2 'System.Numerics.Vector2')

Position of the opponent's Pawn

#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
True if the opponent's Pawn can be captured by en passant


Checks and adds legal move if the Pawn can move 1 square forward

```csharp
private void CheckForwardMove();
```

## Pawn.CheckForwardTwoMove() Method

Checks and adds legal move if the Pawn can move 2 squares forward

```csharp
private void CheckForwardTwoMove();
```

## Pawn.GetVision() Method

Finds all squares this piece could move to if it didn't endanger the king

```csharp
public override void GetVision();
```

## Pawn.Move(Vector2) Method

Responsible for all property changes when the Piece is moved

```csharp
public override void Move(System.Numerics.Vector2 destination);
```
#### Parameters

<a name='Chess.Pawn.Move(System.Numerics.Vector2).destination'></a>

`destination` [System.Numerics.Vector2](https://docs.microsoft.com/en-us/dotnet/api/System.Numerics.Vector2 'System.Numerics.Vector2')

Coordinates of the square the Piece should be moved to

## Pawn.Promote() Method

Asks the Player for a Piece to promote the Pawn to and replaces the Pawn with the new Piece

```csharp
private void Promote();
```