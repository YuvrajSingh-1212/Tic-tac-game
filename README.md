# Tic-Tac-Toe Game

A simple command-line implementation of the classic Tic-Tac-Toe game in C++.

## Features

- Two-player gameplay
- Interactive command-line interface
- Input validation
- Clear game board display
- Win detection
- Draw detection

## How to Play

1. The game is played on a 3x3 grid
2. Players take turns placing their marks (X or O)
3. To make a move, enter row (0-2) and column (0-2) when prompted
4. First player to get 3 marks in a row (horizontal, vertical, or diagonal) wins
5. Game ends in a draw if all cells are filled with no winner

## Build and Run

```bash
g++ game.cpp -o tictactoe
./tictactoe
```

## Sample Output
```
Welcome to Tic-Tac-Toe!
-------------
|   |   |   |
-------------
|   |   |   |
-------------
|   |   |   |
-------------
```

## Implementation Details

The game uses a 2D char array to represent the board and includes functions for:
- Drawing the game board
- Checking for valid moves
- Detecting win conditions
- Alternating between players

## Author
Yuvraj singh chouhan 