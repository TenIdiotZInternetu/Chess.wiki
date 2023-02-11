### [Chess](Chess.md 'Chess')

## GameOver Class

Responsible for checking whether the game should end or not

```csharp
public static class GameOver
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; GameOver

| Fields | |
| :--- | :--- |
| [_boardStates](Chess.GameOver._boardStates.md 'Chess.GameOver._boardStates') | Stores how many times the current board state has been reached |
| [_fiftyMoveCounter](Chess.GameOver._fiftyMoveCounter.md 'Chess.GameOver._fiftyMoveCounter') | Counts the number of moves without a capture or pawn move |

## GameOver._fiftyMoveCounter Field

Counts the number of moves without a capture or pawn move

```csharp
private static int _fiftyMoveCounter;
```

#### Field Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')

## GameOver._boardStates Field

Stores how many times the current board state has been reached

```csharp
private static Dictionary<string,int> _boardStates;
```

#### Field Value
[System.Collections.Generic.Dictionary&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2')[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2')

| Methods | |
| :--- | :--- |
| [GameIsOver()](Chess.GameOver.GameIsOver().md 'Chess.GameOver.GameIsOver()') | Checks if the players reached either a draw or a win |
| [IncreaseFiftyMoveCounter()](Chess.GameOver.IncreaseFiftyMoveCounter().md 'Chess.GameOver.IncreaseFiftyMoveCounter()') | Increase counter counting towards 50 move draw. |
| [ResetFiftyMoveCounter()](Chess.GameOver.ResetFiftyMoveCounter().md 'Chess.GameOver.ResetFiftyMoveCounter()') | Resets the counter counting towards 50 move draw.<br/>Also resets saved board states, since they cannot be reached again. |
| [SaveBoardState()](Chess.GameOver.SaveBoardState().md 'Chess.GameOver.SaveBoardState()') | Save current board state. Count how many times the state has been reached. |

## GameOver.GameIsOver() Method

Checks if the players reached either a draw or a win

```csharp
public static bool GameIsOver();
```

#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
True if the players reached draw or win

## GameOver.IncreaseFiftyMoveCounter() Method

Increase counter counting towards 50 move draw.

```csharp
public static void IncreaseFiftyMoveCounter();
```

## GameOver.ResetFiftyMoveCounter() Method

Resets the counter counting towards 50 move draw.  
Also resets saved board states, since they cannot be reached again.

```csharp
public static void ResetFiftyMoveCounter();
```

## GameOver.SaveBoardState() Method

Save current board state. Count how many times the state has been reached.

```csharp
public static void SaveBoardState();
```