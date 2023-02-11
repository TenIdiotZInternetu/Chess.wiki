### [Chess](Chess.md 'Chess')

## InputController Class

Responsible for reading input from the console and choosing appropriate response.

```csharp
public static class InputController
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; InputController

| Properties | |
| :--- | :--- |
| [PrimaryInputCursor](Chess.InputController.PrimaryInputCursor.md 'Chess.InputController.PrimaryInputCursor') | Position of cursor for primary input |
| [ResolveInput](Chess.InputController.ResolveInput.md 'Chess.InputController.ResolveInput') | Method responsible for creating appropriate response to input |
| [SecondaryInputCursor](Chess.InputController.SecondaryInputCursor.md 'Chess.InputController.SecondaryInputCursor') | Position of cursor for choosing a square to move to |

## InputController.PrimaryInputCursor Property

Position of cursor for primary input

```csharp
private static (int x,int y) PrimaryInputCursor { get; }
```

#### Property Value
[&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[,](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')

## InputController.ResolveInput Property

Method responsible for creating appropriate response to input

```csharp
private static Chess.InputController.InputHandler ResolveInput { get; set; }
```

#### Property Value
[Chess.InputController.InputHandler](https://docs.microsoft.com/en-us/dotnet/api/Chess.InputController.InputHandler 'Chess.InputController.InputHandler')

## InputController.SecondaryInputCursor Property

Position of cursor for choosing a square to move to

```csharp
private static (int x,int y) SecondaryInputCursor { get; }
```

#### Property Value
[&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[,](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')

| Methods | |
| :--- | :--- |
| [AskForLegalMove(Piece)](Chess.InputController.AskForLegalMove(Chess.Piece).md 'Chess.InputController.AskForLegalMove(Chess.Piece)') | Prints the type of chosen Piece and asks the player to choose a square to move to |
| [AskForPromotion()](Chess.InputController.AskForPromotion().md 'Chess.InputController.AskForPromotion()') | Awaits player to choose a piece type to promote to. "Q", "K", "B", "R" are expected inputs. |
| [IsValidSquare(string)](Chess.InputController.IsValidSquare(string).md 'Chess.InputController.IsValidSquare(string)') | Checks if the input has the format of one of the squares on the board |
| [PickAndMovePiece(string)](Chess.InputController.PickAndMovePiece(string).md 'Chess.InputController.PickAndMovePiece(string)') | Picks up a Piece and moves it to a square chosen by the player |
| [ReadInputAndConfirm()](Chess.InputController.ReadInputAndConfirm().md 'Chess.InputController.ReadInputAndConfirm()') | Reads input and handles it |
| [ReadPrimaryInput()](Chess.InputController.ReadPrimaryInput().md 'Chess.InputController.ReadPrimaryInput()') | Awaits player's first input and chooses appropriate response |
| [ResetInput()](Chess.InputController.ResetInput().md 'Chess.InputController.ResetInput()') | Clears the input line |

## InputController.AskForLegalMove(Piece) Method

Prints the type of chosen Piece and asks the player to choose a square to move to

```csharp
private static System.Numerics.Vector2 AskForLegalMove(Chess.Piece pickedPiece);
```
#### Parameters

<a name='Chess.InputController.AskForLegalMove(Chess.Piece).pickedPiece'></a>

`pickedPiece` [Piece](Chess.Piece.md 'Chess.Piece')

The piece to be moved

#### Returns
[System.Numerics.Vector2](https://docs.microsoft.com/en-us/dotnet/api/System.Numerics.Vector2 'System.Numerics.Vector2')  
Coordinate vector of the chosen square

#### Exceptions

[System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException')  
Player's input was empty

[System.ArgumentException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentException 'System.ArgumentException')  
The input was of invalid format

## InputController.AskForPromotion() Method

Awaits player to choose a piece type to promote to. "Q", "K", "B", "R" are expected inputs.

```csharp
public static string AskForPromotion();
```

#### Returns
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
Players input ("Q", "K", "B" or "R")

## InputController.IsValidSquare(string) Method

Checks if the input has the format of one of the squares on the board

```csharp
private static bool IsValidSquare(string input);
```
#### Parameters

<a name='Chess.InputController.IsValidSquare(string).input'></a>

`input` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

Player's input

#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
True if the input string has a valid square format


## InputController.PickAndMovePiece(string) Method

Picks up a Piece and moves it to a square chosen by the player

```csharp
private static void PickAndMovePiece(string input);
```
#### Parameters

<a name='Chess.InputController.PickAndMovePiece(string).input'></a>

`input` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

Player's primary input

#### Exceptions

[System.UnauthorizedAccessException](https://docs.microsoft.com/en-us/dotnet/api/System.UnauthorizedAccessException 'System.UnauthorizedAccessException')  
Player chose a Piece not of his color

[System.ArgumentOutOfRangeException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentOutOfRangeException 'System.ArgumentOutOfRangeException')  
Player chose a square that is not one of their legal moves

## InputController.ReadInputAndConfirm() Method

Reads input and handles it

```csharp
public static bool ReadInputAndConfirm();
```

#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
True if the input was valid and no exceptions were raised

## InputController.ReadPrimaryInput() Method

Awaits player's first input and chooses appropriate response

```csharp
private static string ReadPrimaryInput();
```

#### Returns
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
Player's input

#### Exceptions

[System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException')  
Player's input was empty

[System.ArgumentException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentException 'System.ArgumentException')  
The input was of invalid format

## InputController.ResetInput() Method

Clears the input line

```csharp
private static void ResetInput();
```

## InputController.ResolveInput Property

Method responsible for creating appropriate response to input

```csharp
private static Chess.InputController.InputHandler ResolveInput { get; set; }
```

#### Property Value
[Chess.InputController.InputHandler](https://docs.microsoft.com/en-us/dotnet/api/Chess.InputController.InputHandler 'Chess.InputController.InputHandler')