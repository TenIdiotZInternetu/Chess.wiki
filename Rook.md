### [Chess](Chess.md 'Chess')

## Rook Class

Represents the Queen Piece type

```csharp
public class Rook : Chess.Piece
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [Piece](Chess.Piece.md 'Chess.Piece') &#129106; Rook

| Constructors | |
| :--- | :--- |
| [Rook(Player, int, int)](Chess.Rook.Rook(Chess.Player,int,int).md 'Chess.Rook.Rook(Chess.Player, int, int)') | Represents a single Piece on the Board |

## Rook(Player, int, int) Constructor

Represents a single Piece on the Board

```csharp
public Rook(Chess.Player owner, int xPosition, int yPosition);
```
#### Parameters

<a name='Chess.Rook.Rook(Chess.Player,int,int).owner'></a>

`owner` [Player](Chess.Player.md 'Chess.Player')

Player that controls this Piece

<a name='Chess.Rook.Rook(Chess.Player,int,int).xPosition'></a>

`xPosition` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')

File (column) this Piece starts at

<a name='Chess.Rook.Rook(Chess.Player,int,int).yPosition'></a>

`yPosition` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')

Rank (row) this Piece starts at

| Fields | |
| :--- | :--- |
| [Moved](Chess.Rook.Moved.md 'Chess.Rook.Moved') | True if the Rook has moved at least once during the game |

## Rook.Moved Field

True if the Rook has moved at least once during the game

```csharp
public bool Moved;
```

#### Field Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')

| Properties | |
| :--- | :--- |
| [ShiftVectors](Chess.Rook.ShiftVectors.md 'Chess.Rook.ShiftVectors') | Assigned to Queen, Rook and Bishop. Contains all possible directions of movement. |
| [Symbol](Chess.Rook.Symbol.md 'Chess.Rook.Symbol') | Character to be used when printing the Piece |

## Rook.ShiftVectors Property

Assigned to Queen, Rook and Bishop. Contains all possible directions of movement.

```csharp
protected override Vector2[] ShiftVectors => new[] 
    {
        new Vector2(0, 1), new Vector2(0, -1),
        new Vector2(1, 0), new Vector2(-1, 0),
    };
```

#### Property Value
[System.Numerics.Vector2](https://docs.microsoft.com/en-us/dotnet/api/System.Numerics.Vector2 'System.Numerics.Vector2')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')


Character to be used when printing the Piece

```csharp
protected override string Symbol => "R";
```

#### Property Value
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

| Methods | |
| :--- | :--- |
| [Move(Vector2)](Chess.Rook.Move(System.Numerics.Vector2).md 'Chess.Rook.Move(System.Numerics.Vector2)') | Responsible for all property changes when the Piece is moved |

## Rook.Move(Vector2) Method

Responsible for all property changes when the Piece is moved

```csharp
public override void Move(System.Numerics.Vector2 position);
```
#### Parameters

<a name='Chess.Rook.Move(System.Numerics.Vector2).position'></a>

`position` [System.Numerics.Vector2](https://docs.microsoft.com/en-us/dotnet/api/System.Numerics.Vector2 'System.Numerics.Vector2')