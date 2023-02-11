### [Chess](Chess.md 'Chess')

## Knight Class

Represents the Knight Piece type

```csharp
public class Knight : Chess.Piece
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [Piece](Chess.Piece.md 'Chess.Piece') &#129106; Knight

| Constructors | |
| :--- | :--- |
| [Knight(Player, int, int)](Chess.Knight.Knight(Chess.Player,int,int).md 'Chess.Knight.Knight(Chess.Player, int, int)') | Represents a single Piece on the Board |

## Knight(Player, int, int) Constructor

Represents a single Piece on the Board

```csharp
public Knight(Chess.Player owner, int xPosition, int yPosition);
```
#### Parameters

<a name='Chess.Knight.Knight(Chess.Player,int,int).owner'></a>

`owner` [Player](Chess.Player.md 'Chess.Player')

Player that controls this Piece

<a name='Chess.Knight.Knight(Chess.Player,int,int).xPosition'></a>

`xPosition` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')

File (column) this Piece starts at

<a name='Chess.Knight.Knight(Chess.Player,int,int).yPosition'></a>

`yPosition` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')

Rank (row) this Piece starts at

| Properties | |
| :--- | :--- |
| [Symbol](Chess.Knight.Symbol.md 'Chess.Knight.Symbol') | Character to be used when printing the Piece |

## Knight.Symbol Property

Character to be used when printing the Piece

```csharp
protected override string Symbol => "K";
```

#### Property Value
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

| Methods | |
| :--- | :--- |
| [GetVision()](Chess.Knight.GetVision().md 'Chess.Knight.GetVision()') | Finds all squares this piece could move to if it didn't endanger the king |

## Knight.GetVision() Method

Finds all squares this piece could move to if it didn't endanger the king

```csharp
public override void GetVision();
```
