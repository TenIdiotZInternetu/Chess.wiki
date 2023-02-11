### [Chess](Chess.md 'Chess')

## Queen Class

Represents the Queen Piece type

```csharp
public class Queen : Chess.Piece
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [Piece](Chess.Piece.md 'Chess.Piece') &#129106; Queen

| Constructors | |
| :--- | :--- |
| [Queen(Player, int, int)](Chess.Queen.Queen(Chess.Player,int,int).md 'Chess.Queen.Queen(Chess.Player, int, int)') | Represents a single Piece on the Board |

## Queen(Player, int, int) Constructor

Represents a single Piece on the Board

```csharp
public Queen(Chess.Player owner, int xPosition, int yPosition);
```
#### Parameters

<a name='Chess.Queen.Queen(Chess.Player,int,int).owner'></a>

`owner` [Player](Chess.Player.md 'Chess.Player')

Player that controls this Piece

<a name='Chess.Queen.Queen(Chess.Player,int,int).xPosition'></a>

`xPosition` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')

File (column) this Piece starts at

<a name='Chess.Queen.Queen(Chess.Player,int,int).yPosition'></a>

`yPosition` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')

Rank (row) this Piece starts at

| Properties | |
| :--- | :--- |
| [ShiftVectors](Chess.Queen.ShiftVectors.md 'Chess.Queen.ShiftVectors') | Assigned to Queen, Rook and Bishop. Contains all possible directions of movement. |
| [Symbol](Chess.Queen.Symbol.md 'Chess.Queen.Symbol') | Character to be used when printing the Piece |

## Queen.ShiftVectors Property

Assigned to Queen, Rook and Bishop. Contains all possible directions of movement.

```csharp
protected override Vector2[] ShiftVectors => new[]
    {
        new Vector2(0, 1), new Vector2(0, -1),
        new Vector2(1, 0), new Vector2(-1, 0),
        new Vector2(1, 1), new Vector2(-1, -1),
        new Vector2(1, -1), new Vector2(-1, 1)
    };
```

#### Property Value
[System.Numerics.Vector2](https://docs.microsoft.com/en-us/dotnet/api/System.Numerics.Vector2 'System.Numerics.Vector2')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')


## Queen.Symbol Property

Character to be used when printing the Piece

```csharp
protected override string Symbol => "Q";
```

#### Property Value
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')
