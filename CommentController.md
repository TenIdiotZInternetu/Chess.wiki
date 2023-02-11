## CommentController Class

Responsible for printing information and warnings during the game

```csharp
public static class CommentController
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; CommentController

| Properties | |
| :--- | :--- |
| [PlayerOnMoveCursor](Chess.CommentController.PlayerOnMoveCursor.md 'Chess.CommentController.PlayerOnMoveCursor') | Position of cursor for comments requiring action from player |
| [TurnCursor](Chess.CommentController.TurnCursor.md 'Chess.CommentController.TurnCursor') | Position of cursor for printing turn number |
| [WarningCursor](Chess.CommentController.WarningCursor.md 'Chess.CommentController.WarningCursor') | Position of cursor for warnings as a reaction to invalid input |

## CommentController.PlayerOnMoveCursor Property

Position of cursor for comments requiring action from player

```csharp
private static (int x,int y) PlayerOnMoveCursor { get; }
```

#### Property Value


[&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[,](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')

## CommentController.TurnCursor Property

Position of cursor for printing turn number

```csharp
private static (int x,int y) TurnCursor { get; }
```

#### Property Value
[&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[,](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')

## CommentController.WarningCursor Property

Position of cursor for warnings as a reaction to invalid input

```csharp
private static (int x,int y) WarningCursor { get; }
```

#### Property Value
[&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[,](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')

| Methods | |
| :--- | :--- |
| [AddPadding(string)](Chess.CommentController.AddPadding(string).md 'Chess.CommentController.AddPadding(string)') | Adds whitespaces before text to align it to the center of window |
| [ResetComments()](Chess.CommentController.ResetComments().md 'Chess.CommentController.ResetComments()') | Clears all lines of comments |
| [ResetWarning()](Chess.CommentController.ResetWarning().md 'Chess.CommentController.ResetWarning()') | Clears the warning text |
| [Write50MoveRule()](Chess.CommentController.Write50MoveRule().md 'Chess.CommentController.Write50MoveRule()') | Prints a the reason for end of game |
| [WriteCheck(Player)](Chess.CommentController.WriteCheck(Chess.Player).md 'Chess.CommentController.WriteCheck(Chess.Player)') | Prints "[player] is in check!" |
| [WriteCheckmate(Player)](Chess.CommentController.WriteCheckmate(Chess.Player).md 'Chess.CommentController.WriteCheckmate(Chess.Player)') | Prints a the reason for end of game |
| [WriteInsufficientMaterial()](Chess.CommentController.WriteInsufficientMaterial().md 'Chess.CommentController.WriteInsufficientMaterial()') | Prints a the reason for end of game |
| [WritePlayerOnMove(Player)](Chess.CommentController.WritePlayerOnMove(Chess.Player).md 'Chess.CommentController.WritePlayerOnMove(Chess.Player)') | Prints "[player] to move" |
| [WritePromotionComment()](Chess.CommentController.WritePromotionComment().md 'Chess.CommentController.WritePromotionComment()') | Prints "Choose piece to promote to (K, Q, R, B)" |
| [WriteRepetition()](Chess.CommentController.WriteRepetition().md 'Chess.CommentController.WriteRepetition()') | Prints a the reason for end of game |
| [WriteStalemate()](Chess.CommentController.WriteStalemate().md 'Chess.CommentController.WriteStalemate()') | Prints a the reason for end of game |
| [WriteTurnNumber(int)](Chess.CommentController.WriteTurnNumber(int).md 'Chess.CommentController.WriteTurnNumber(int)') | Prints "Move [moveNumber]" |
| [WriteWarning(string)](Chess.CommentController.WriteWarning(string).md 'Chess.CommentController.WriteWarning(string)') | Prints warning about invalid input |

## CommentController.AddPadding(string) Method

Adds whitespaces before text to align it to the center of window

```csharp
private static string AddPadding(string text);
```
#### Parameters

<a name='Chess.CommentController.AddPadding(string).text'></a>

`text` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

Text to be centered

#### Returns
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
Padded text

## CommentController.ResetComments() Method

Clears all lines of comments

```csharp
public static void ResetComments();
```

## CommentController.ResetWarning() Method

Clears the warning text

```csharp
private static void ResetWarning();
```

## CommentController.Write50MoveRule() Method

Prints "Draw by 50 Move Rule!"

```csharp
public static void Write50MoveRule();
```


## CommentController.WriteCheck(Player) Method

Prints "[player] is in check!"

```csharp
public static void WriteCheck(Chess.Player player);
```
#### Parameters

<a name='Chess.CommentController.WriteCheck(Chess.Player).player'></a>

`player` [Player](Chess.Player.md 'Chess.Player')

## CommentController.WriteCheckmate(Player) Method

Prints "Checkmate! [player] wins!"

```csharp
public static void WriteCheckmate(Chess.Player player);
```
#### Parameters

<a name='Chess.CommentController.WriteCheckmate(Chess.Player).player'></a>

`player` [Player](Chess.Player.md 'Chess.Player')

## CommentController.WriteInsufficientMaterial() Method

Prints "Draw by Insufficient Material"

```csharp
public static void WriteInsufficientMaterial();
```

## CommentController.WritePlayerOnMove(Player) Method

Prints "[player] to move"

```csharp
public static void WritePlayerOnMove(Chess.Player player);
```
#### Parameters

<a name='Chess.CommentController.WritePlayerOnMove(Chess.Player).player'></a>

`player` [Player](Chess.Player.md 'Chess.Player')

## CommentController.WritePromotionComment() Method

Prints "Choose piece to promote to (K, Q, R, B)"

```csharp
public static void WritePromotionComment();
```

## CommentController.WriteRepetition() Method
Prints "Draw by Repetition"

```csharp
public static void WriteRepetition();
```

## CommentController.WriteStalemate() Method

Prints "Stalemate! No One Wins!"

```csharp
public static void WriteStalemate();
```

## CommentController.WriteTurnNumber(int) Method

Prints "Move [moveNumber]"

```csharp
public static void WriteTurnNumber(int moveNumber);
```
#### Parameters

<a name='Chess.CommentController.WriteTurnNumber(int).moveNumber'></a>

`moveNumber` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')

## CommentController.WriteWarning(string) Method

Prints warning about invalid input

```csharp
public static void WriteWarning(string text);
```
#### Parameters

<a name='Chess.CommentController.WriteWarning(string).text'></a>

`text` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

Text to be printed