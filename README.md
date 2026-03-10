# Chess Game

A Player vs Player Chess Game built in C++ using the SFML graphics library.

## Features

- Full PvP chess gameplay on an 8x8 board
- Graphical interface with piece sprites and move highlighting
- Check, checkmate, and stalemate detection
- Turn indicator and move counter
- Restart button to begin a new game

## Prerequisites

### SFML (Linux)

```bash
sudo apt-get install libsfml-dev
```

## Building & Running

From the `src/` directory:

```bash
g++ -c main.cpp Square.cpp Pieces.cpp Knight.cpp Bishop.cpp King.cpp Queen.cpp Pawn.cpp Rook.cpp Game.cpp
g++ main.o Square.o Pieces.o Knight.o Bishop.o King.o Queen.o Pawn.o Rook.o Game.o -lsfml-graphics -lsfml-window -lsfml-system
./a.out
```

## Architecture

- **Game** — Main game loop, board state, turn management, rendering
- **Pieces** — Abstract base class for all chess pieces
- **King, Queen, Bishop, Knight, Rook, Pawn** — Individual piece logic and move generation
- **Square** — Represents a single cell on the board

## Technologies

- C++17
- SFML 2.x (Graphics, Window, System)

