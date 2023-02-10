# Chess #

## Type Board

 Represents status of each square on the Board. Is Responsible for Piece movement. 



---
#### Property Board.Pieces

 Gets the Board as a 2D array of Pieces 



---
#### Method Board.NormalizeBoard

 Converts board to string representation, where first 8 characters are the eight rank, last 8 characters are the first rank. Each character represents a piece, 0 represents empty square 

**Returns**: The string representation of the Board



---
#### Method Board.GetPiece(System.Int32,System.Int32)

 Returns the piece at the given position on the board 

|Name | Description |
|-----|------|
|x: |File (Column) of the Piece|
|y: |Rank (Row) of the Piece|
**Returns**: The piece at given position



---
#### Method Board.GetPiece(System.Numerics.Vector2)

 Returns the piece at the given position on the board 

|Name | Description |
|-----|------|
|position: |Coordinate vector with file and rank of the Piece|
**Returns**: The piece at given position



---
#### Method Board.PutPiece(Chess.Piece)

 Places Piece on the board with position given by the Position property of the Piece. Piece is removed from its previous position. Any Piece previously occupying the square is removed from the game. 

|Name | Description |
|-----|------|
|piece: |Piece to be put on the board|


---
#### Method Board.RemovePiece(System.Int32,System.Int32)

 Removes Piece from the given square. 

|Name | Description |
|-----|------|
|x: |File (Column) of the Piece|
|y: |Rank (Row) of the Piece|


---
#### Method Board.RemovePiece(System.Numerics.Vector2)

 Removes Piece from the given square. 

|Name | Description |
|-----|------|
|position: |Coordinate vector with file and rank of the Piece|


---
#### Method Board.PickPiece(System.Int32,System.Int32)

 Draws all legal moves of the Piece at the given position. The Piece is expected to move to one of the drawn squares. 

|Name | Description |
|-----|------|
|x: |File (Column) of the Piece|
|y: |Rank (Row) of the Piece|
**Returns**: Piece at the given Position



---
#### Method Board.PickPiece(Chess.Piece)

 Draws all legal moves of the Piece at the given position. The Piece is expected to move to one of the drawn squares. 

|Name | Description |
|-----|------|
|piece: |The Piece expected to move|
**Returns**: Piece at the given position



---
#### Method Board.SetDefaultPiecePositions

 Initiates all Pieces and puts them on the board in their starting positions. 



---
#### Method Board.IsSquareOutOfBounds(System.Int32,System.Int32)

 Checks if the given coordinates are a valid square within the board. 

|Name | Description |
|-----|------|
|x: |File (Column) of the square|
|y: |Rank (Row) of the square|
**Returns**: True if the square doesn't lie on the Board



---
#### Method Board.IsSquareOutOfBounds(System.Numerics.Vector2)

 Checks if the given coordinates are a valid square within the board. 

|Name | Description |
|-----|------|
|position: |Coordinate vector with file and rank of the square|
**Returns**: True if the square doesn't lie on the Board



---
#### Method Board.IsSquareFree(System.Numerics.Vector2)

 Checks if the square on the given position is occupied by any Piece 

|Name | Description |
|-----|------|
|position: |Coordinate vector with file and rank of the square|
**Returns**: True if the square isn't occupied by any Piece



---
#### Method Board.IsPieceOppositeColor(Chess.Piece,System.Numerics.Vector2)

 Checks if the square on the given position is occupied by a Piece of opposite color. 

|Name | Description |
|-----|------|
|attacker: |The Piece of which color should be opposite to the given square|
|position: |Coordinate vector with file and rank of the square|
**Returns**: True if the Piece at given position is of opposite color to the attacker