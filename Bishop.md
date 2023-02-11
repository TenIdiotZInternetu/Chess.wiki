### [Chess](Chess.md 'Chess')

## Bishop Class

Represents the Bishop Piece type

```csharp
public class Bishop : Chess.Piece
```

## Bishop(Player, int, int) Constructor

Represents a single Piece on the Board

```csharp
public Bishop(Chess.Player owner, int xPosition, int yPosition);
```
#### Parameters

<a name='Chess.Bishop.Bishop(Chess.Player,int,int).owner'></a>

`owner` [Player](Chess.Player.md 'Chess.Player')

Player that controls this Piece

<a name='Chess.Bishop.Bishop(Chess.Player,int,int).xPosition'></a>

`xPosition` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')

File (column) this Piece starts at

<a name='Chess.Bishop.Bishop(Chess.Player,int,int).yPosition'></a>

`yPosition` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')

Rank (row) this Piece starts at

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [Piece](Chess.Piece.md 'Chess.Piece') &#129106; Bishop

| Constructors | |
| :--- | :--- |
| [Bishop(Player, int, int)](Chess.Bishop.Bishop(Chess.Player,int,int).md 'Chess.Bishop.Bishop(Chess.Player, int, int)') | Represents a single Piece on the Board |

| Properties | |
| :--- | :--- |
| [ShiftVectors](Chess.Bishop.ShiftVectors.md 'Chess.Bishop.ShiftVectors') | Assigned to Queen, Rook and Bishop. Contains all possible directions of movement. |
| [Symbol](Chess.Bishop.Symbol.md 'Chess.Bishop.Symbol') | Character to be used when printing the Piece |


## Bishop.Symbol Property

Character to be used when printing the Piece

```csharp
protected override string Symbol { get; }
```

#### Property Value
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')


## Bishop.ShiftVectors Property

Assigned to Queen, Rook and Bishop. Contains all possible directions of movement.

```csharp
protected override System.Numerics.Vector2[] ShiftVectors { get; }
```

#### Property Value
[System.Numerics.Vector2](https://docs.microsoft.com/en-us/dotnet/api/System.Numerics.Vector2 'System.Numerics.Vector2')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')