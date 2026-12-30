[README(1).md](https://github.com/user-attachments/files/37011259/README.1.md)
# Perfect Tic-Tac-Toe AI

A C++ implementation of Tic-Tac-Toe powered by the **Minimax algorithm**, featuring a graphical desktop application built with **Qt 6** and a standalone command-line implementation.

The project demonstrates adversarial search, recursive decision-making, backtracking, object-oriented programming, and graphical user interface development.

## Features

### Graphical Interface (GUI)

- Interactive 3 × 3 Tic-Tac-Toe board.
- Human-versus-AI gameplay.
- Select whether the AI goes first.
- Option to configure whether the AI opens with the center square.
- Win and draw detection with game-over notifications.
- Board reset functionality.
- Packaged 64-bit Windows application with Qt runtime libraries.

### Command-Line Interface (CLI)

- Text-based 3 × 3 board.
- AI-versus-AI gameplay with a selectable starting side.
- Recursive Minimax search.
- Human-player input and validation logic implemented separately in the `Player` class.

## Minimax Algorithm

Minimax evaluates possible future board states recursively, assuming that both players make optimal decisions. The AI selects the move that maximizes its expected outcome, while the opponent is modeled as minimizing that outcome.

The standalone C++ implementation uses the following terminal-state scores:

| Game outcome | Score |
| --- | ---: |
| AI wins | +1 |
| Draw | 0 |
| AI loses | -1 |

After each simulated move, the board is restored through backtracking.

With correct game-state detection and optimal play, Tic-Tac-Toe is a solved game: an optimal player cannot be defeated, and two optimal players always draw.

## Getting Started

### Option 1: Run the Windows GUI

1. Download [`tic_tac_toe_ai.rar`](https://github.com/WayneKu78945/Perfect-Tic-Tac-Toe-Ai/blob/main/tic_tac_toe_ai.rar).
2. Extract the entire archive using 7-Zip or WinRAR.
3. Open the extracted `done` folder.
4. Launch `test.exe` to start the application.

Keep the executable and its accompanying Qt DLLs and plugin folders together.

### Option 2: Build the CLI from Source

A C++ compiler is required.

```bash
git clone https://github.com/WayneKu78945/Perfect-Tic-Tac-Toe-Ai.git
cd Perfect-Tic-Tac-Toe-Ai
g++ -std=c++11 tic_tac_toe_ai.cpp -o tic_tac_toe_ai
```

On Linux or macOS:

```bash
./tic_tac_toe_ai
```

On Windows PowerShell:

```powershell
.\tic_tac_toe_ai.exe
```

## Project Structure

| File / Component | Description |
| --- | --- |
| `tic_tac_toe_ai.cpp` | Standalone C++ command-line implementation. |
| `tic_tac_toe_ai.rar` | Packaged Qt desktop application for Windows. |
| `done/test.exe` | GUI application executable inside the archive. |
| `Game` | CLI board management and game-state checking. |
| `Player` | CLI player representation and human input validation. |
| `AI_Player` | CLI Minimax-based AI move selection. |
| `TicTacToe` | Qt widget for board rendering, mouse input, and game logic. |
| `MainWindow` | Qt application window. |

## Technologies

- C++
- Qt 6.10.1 / Qt Widgets
- Minimax algorithm
- Recursive game-tree search and backtracking
- Object-oriented programming
- Event-driven GUI programming

## Current Status

The Windows GUI is distributed as a prebuilt application. The complete editable Qt project source and build configuration are not currently included in the repository.

The CLI entry point runs AI-versus-AI matches; human-player input methods are implemented but not enabled in its main loop. Its game-over check also needs to use uppercase `X` and `O` to match the board markers.
