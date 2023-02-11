### [Chess](Chess.md 'Chess')

## Piece Class

Represents a single Piece on the Board

```csharp
public abstract class Piece
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; Piece

Derived  
&#8627; [Bishop](Chess.Bishop.md 'Chess.Bishop')  
&#8627; [King](Chess.King.md 'Chess.King')  
&#8627; [Knight](Chess.Knight.md 'Chess.Knight')  
&#8627; [Pawn](Chess.Pawn.md 'Chess.Pawn')  
&#8627; [Queen](Chess.Queen.md 'Chess.Queen')  
&#8627; [Rook](Chess.Rook.md 'Chess.Rook')

| Constructors | |
| :--- | :--- |
| [Piece(Player, int, int)](Chess.Piece.Piece(Chess.Player,int,int).md 'Chess.Piece.Piece(Chess.Player, int, int)') | Represents a single Piece on the Board |

## Piece(Player, int, int) Constructor

Represents a single Piece on the Board

```csharp
protected Piece(Chess.Player owner, int xPosition, int yPosition);
```
#### Parameters

<a name='Chess.Piece.Piece(Chess.Player,int,int).owner'></a>

`owner` [Player](Chess.Player.md 'Chess.Player')

Player that controls this Piece

<a name='Chess.Piece.Piece(Chess.Player,int,int).xPosition'></a>

`xPosition` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')

File (column) this Piece starts at

<a name='Chess.Piece.Piece(Chess.Player,int,int).yPosition'></a>

`yPosition` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')

Rank (row) this Piece starts at

| Fields | |
| :--- | :--- |
| [Color](Chess.Piece.Color.md 'Chess.Piece.Color') | Color to be used when printing the Piece |
| [Owner](Chess.Piece.Owner.md 'Chess.Piece.Owner') | Player that controls the Piece |
| [Position](Chess.Piece.Position.md 'Chess.Piece.Position') | Coordinate vector with file and rank of the Piece |

## Piece.Color Field

Color to be used when printing the Piece

```csharp
public readonly ConsoleColor Color;
```

#### Field Value
[System.ConsoleColor](https://docs.microsoft.com/en-us/dotnet/api/System.ConsoleColor 'System.ConsoleColor')

## Piece.Owner Field

Player that controls the Piece

```csharp
public readonly Player Owner;
```

#### Field Value
[Player](Chess.Player.md 'Chess.Player')

## Piece.Position Field

Coordinate vector with file and rank of the Piece

```csharp
public Vector2 Position;
```

#### Field Value
[System.Numerics.Vector2](https://docs.microsoft.com/en-us/dotnet/api/System.Numerics.Vector2 'System.Numerics.Vector2')

| Properties | |
| :--- | :--- |
| [IsLongRange](Chess.Piece.IsLongRange.md 'Chess.Piece.IsLongRange') | True for Queen, Rook and Bishop |
| [LegalMoves](Chess.Piece.LegalMoves.md 'Chess.Piece.LegalMoves') | All square this piece is able to move to this turn |
| [ShiftVectors](Chess.Piece.ShiftVectors.md 'Chess.Piece.ShiftVectors') | Assigned to Queen, Rook and Bishop. Contains all possible directions of movement. |
| [Symbol](Chess.Piece.Symbol.md 'Chess.Piece.Symbol') | Character to be used when printing the Piece |
| [Vision](Chess.Piece.Vision.md 'Chess.Piece.Vision') | All squares this piece could move to if it didn't endanger the king |

## Piece.IsLongRange Property

True for Queen, Rook and Bishop

```csharp
protected bool IsLongRange { get; }
```

#### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')

## Piece.LegalMoves Property

All square this piece is able to move to this turn

```csharp
public System.Collections.Generic.List<System.Numerics.Vector2> LegalMoves { get; set; }
```

#### Property Value
[System.Collections.Generic.List&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')[System.Numerics.Vector2](https://docs.microsoft.com/en-us/dotnet/api/System.Numerics.Vector2 'System.Numerics.Vector2')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')

## Piece.ShiftVectors Property

Assigned to Queen, Rook and Bishop. Contains all possible directions of movement.

```csharp
protected virtual System.Numerics.Vector2[] ShiftVectors { get; }
```

#### Property Value
[System.Numerics.Vector2](https://docs.microsoft.com/en-us/dotnet/api/System.Numerics.Vector2 'System.Numerics.Vector2')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')

## Piece.Symbol Property

Character to be used when printing the Piece

```csharp
protected abstract string Symbol { get; }
```

#### Property Value
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

## Piece.Vision Property

All squares this piece could move to if it didn't endanger the king

```csharp
public System.Collections.Generic.List<System.Numerics.Vector2> Vision { get; set; }
```

#### Property Value
[System.Collections.Generic.List&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')[System.Numerics.Vector2](https://docs.microsoft.com/en-us/dotnet/api/System.Numerics.Vector2 'System.Numerics.Vector2')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')

| Methods | |
| :--- | :--- |
| [BlocksCheck(Vector2)](Chess.Piece.BlocksCheck(System.Numerics.Vector2).md 'Chess.Piece.BlocksCheck(System.Numerics.Vector2)') | Checks if the Piece interferes opponent's attack |
| [CapturesThreat(Vector2)](Chess.Piece.CapturesThreat(System.Numerics.Vector2).md 'Chess.Piece.CapturesThreat(System.Numerics.Vector2)') | Checks if the captured Piece is the one delivering the check |
| [ExposesKing()](Chess.Piece.ExposesKing().md 'Chess.Piece.ExposesKing()') | Checks if moving the Piece would expose the king to Check |
| [FindLegalMoves()](Chess.Piece.FindLegalMoves().md 'Chess.Piece.FindLegalMoves()') | Finds all squares this piece is able to move to this turn |
| [GetVision()](Chess.Piece.GetVision().md 'Chess.Piece.GetVision()') | Finds all squares this piece could move to if it didn't endanger the king |
| [Move(Vector2)](Chess.Piece.Move(System.Numerics.Vector2).md 'Chess.Piece.Move(System.Numerics.Vector2)') | Responsible for all property changes when the Piece is moved |

## Piece.BlocksCheck(Vector2) Method

Checks if the Piece interferes opponent's attack

```csharp
private bool BlocksCheck(System.Numerics.Vector2 destination);
```
#### Parameters

<a name='Chess.Piece.BlocksCheck(System.Numerics.Vector2).destination'></a>

`destination` [System.Numerics.Vector2](https://docs.microsoft.com/en-us/dotnet/api/System.Numerics.Vector2 'System.Numerics.Vector2')

Coordinates of the square the Piece would've blocked

#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
True if the attack is interfered

## Piece.CapturesThreat(Vector2) Method

Checks if the captured Piece is the one delivering the check

```csharp
private bool CapturesThreat(System.Numerics.Vector2 destination);
```
#### Parameters

<a name='Chess.Piece.CapturesThreat(System.Numerics.Vector2).destination'></a>

`destination` [System.Numerics.Vector2](https://docs.microsoft.com/en-us/dotnet/api/System.Numerics.Vector2 'System.Numerics.Vector2')

Coordinates of the captured Piece

#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
True if the Captured Piece is the threat

## Piece.ExposesKing() Method

Checks if moving the Piece would expose the king to Check

```csharp
private bool ExposesKing();
```

#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
True if the owner's king would be in Check after the move

## Piece.FindLegalMoves() Method

Finds all squares this piece is able to move to this turn

```csharp
public virtual void FindLegalMoves();
```

## Piece.GetVision() Method

Finds all squares this piece could move to if it didn't endanger the king

```csharp
public virtual void GetVision();
```

## Piece.Move(Vector2) Method

Responsible for all property changes when the Piece is moved

```csharp
public virtual void Move(System.Numerics.Vector2 destination);
```
#### Parameters

<a name='Chess.Piece.Move(System.Numerics.Vector2).destination'></a>

`destination` [System.Numerics.Vector2](https://docs.microsoft.com/en-us/dotnet/api/System.Numerics.Vector2 'System.Numerics.Vector2')

Coordinates of the square the Piece should be moved to
