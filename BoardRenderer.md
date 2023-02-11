## BoardRenderer Class

Is Responsible for printing the Board to the Console

```csharp
public static class BoardRenderer
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; BoardRenderer

| Fields | |
| :--- | :--- |
| [BoardXPosition](Chess.BoardRenderer.BoardXPosition.md 'Chess.BoardRenderer.BoardXPosition') | X position of the top left corner of the Board |
| [BoardYPosition](Chess.BoardRenderer.BoardYPosition.md 'Chess.BoardRenderer.BoardYPosition') | Y position of the top left corner of the Board |

## BoardRenderer.BoardXPosition Field

X position of the top left corner of the Board

```csharp
private const int BoardXPosition = 8;
```

#### Field Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')

## BoardRenderer.BoardYPosition Field

Y position of the top left corner of the Board

```csharp
private const int BoardYPosition = 11;
```

#### Field Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')

| Methods | |
| :--- | :--- |
| [RenderBoard()](Chess.BoardRenderer.RenderBoard().md 'Chess.BoardRenderer.RenderBoard()') | Print the whole Board with Pieces to the Console |
| [RenderCoordinates()](Chess.BoardRenderer.RenderCoordinates().md 'Chess.BoardRenderer.RenderCoordinates()') | Prints the numbers of the ranks and the letters of the files to the Console |
| [RenderSquare(int, int, ConsoleColor)](Chess.BoardRenderer.RenderSquare(int,int,System.ConsoleColor).md 'Chess.BoardRenderer.RenderSquare(int, int, System.ConsoleColor)') | Render single Square with Piece occupying it to the Console |
| [RenderSquare(Vector2, ConsoleColor)](Chess.BoardRenderer.RenderSquare(System.Numerics.Vector2,System.ConsoleColor).md 'Chess.BoardRenderer.RenderSquare(System.Numerics.Vector2, System.ConsoleColor)') | Render single Square with Piece occupying it to the Console |


## BoardRenderer.RenderBoard() Method

Print the whole Board with Pieces to the Console

```csharp
public static void RenderBoard();
```

## BoardRenderer.RenderCoordinates() Method

Prints the numbers of the ranks and the letters of the files to the Console

```csharp
public static void RenderCoordinates();
```

## BoardRenderer.RenderSquare(int, int, ConsoleColor) Method

Render single Square with Piece occupying it to the Console

```csharp
public static void RenderSquare(int squareX, int squareY, System.ConsoleColor bgColor);
```
#### Parameters

<a name='Chess.BoardRenderer.RenderSquare(int,int,System.ConsoleColor).squareX'></a>

`squareX` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')

X coordinate of the square

<a name='Chess.BoardRenderer.RenderSquare(int,int,System.ConsoleColor).squareY'></a>

`squareY` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')

Y coordinate of the square

<a name='Chess.BoardRenderer.RenderSquare(int,int,System.ConsoleColor).bgColor'></a>

`bgColor` [System.ConsoleColor](https://docs.microsoft.com/en-us/dotnet/api/System.ConsoleColor 'System.ConsoleColor')

Print color of the square

## BoardRenderer.RenderSquare(Vector2, ConsoleColor) Method

Render single Square with Piece occupying it to the Console

```csharp
public static void RenderSquare(System.Numerics.Vector2 squarePosition, System.ConsoleColor bgColor);
```
#### Parameters

<a name='Chess.BoardRenderer.RenderSquare(System.Numerics.Vector2,System.ConsoleColor).squarePosition'></a>

`squarePosition` [System.Numerics.Vector2](https://docs.microsoft.com/en-us/dotnet/api/System.Numerics.Vector2 'System.Numerics.Vector2')

Coordinate vector with file and rank of the square

<a name='Chess.BoardRenderer.RenderSquare(System.Numerics.Vector2,System.ConsoleColor).bgColor'></a>

`bgColor` [System.ConsoleColor](https://docs.microsoft.com/en-us/dotnet/api/System.ConsoleColor 'System.ConsoleColor')

Print color of the square