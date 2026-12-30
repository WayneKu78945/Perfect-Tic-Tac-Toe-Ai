[README.md](https://github.com/user-attachments/files/37011127/README.md)
# Perfect Tic-Tac-Toe AI

A C++ implementation of Tic-Tac-Toe using the **Minimax algorithm** to evaluate possible moves and select an optimal strategy. The project demonstrates adversarial search, recursive decision-making, backtracking, and object-oriented programming.

## Features

- 3 × 3 Tic-Tac-Toe board with a command-line interface.
- AI move selection using recursive Minimax.
- Evaluation of win, loss, and draw states.
- AI-versus-AI gameplay with a selectable starting side.
- Human-player input and validation logic implemented in the `Player` class.

## Minimax Algorithm

The AI simulates all possible legal moves recursively and assumes that its opponent also plays optimally.

| Game outcome | Score |
| --- | ---: |
| AI wins | +1 |
| Draw | 0 |
| AI loses | -1 |

The maximizing player selects the move with the highest score, while the minimizing player selects the lowest score. Each simulated move is undone after evaluation to restore the board.

On a standard Tic-Tac-Toe board, optimal play by both sides results in a draw.

## Project Structure

| Component | Description |
| --- | --- |
| `Game` | Board management, move placement, and game-state checking. |
| `Player` | Player representation and human input validation. |
| `AI_Player` | Extends `Player` with Minimax-based move selection. |
| `tic_tac_toe_ai.cpp` | Main C++ source file. |

## Getting Started

Clone the repository and compile the source using a C++ compiler such as GCC:

```bash
git clone https://github.com/WayneKu78945/Perfect-Tic-Tac-Toe-Ai.git
cd Perfect-Tic-Tac-Toe-Ai
g++ -std=c++11 tic_tac_toe_ai.cpp -o tic_tac_toe_ai
```

Run the program:

```bash
./tic_tac_toe_ai
```

On Windows PowerShell:

```powershell
.\tic_tac_toe_ai.exe
```

## Current Status

The current entry point runs AI-versus-AI matches. The human-player input method is implemented but is not enabled in the main game loop.

The Minimax implementation is designed to choose optimal moves; the current game-over check needs a capitalization fix to consistently recognize the uppercase board markers.

## Technologies

- C++
- Minimax
- Recursive game-tree search
- Backtracking
- Object-oriented programming
