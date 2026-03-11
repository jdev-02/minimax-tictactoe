# Minimax Tic-Tac-Toe

A fully playable Tic-Tac-Toe game with an AI opponent powered by the Minimax algorithm.

## Features

- **Player vs Player** — two humans play locally
- **Player vs AI** — play against an unbeatable Minimax AI
- **AI vs AI** — watch two Minimax agents play each other
- Full Pygame GUI with animated win-line drawing

## Technical Approach

The AI uses the **Minimax algorithm** — a recursive game-tree search that evaluates every possible future state of the board to guarantee optimal play. The AI cannot be beaten; best case for the human player is a draw.

Key implementation details:
- `Board.Copy()` creates non-destructive board snapshots for tree traversal
- `AI.MiniMax()` recursively alternates between maximizing and minimizing players
- Terminal states return +1 (AI win), -1 (human win), or 0 (draw)

## How to Run

```bash
pip install -r requirements.txt
python TicTacToe.py
```

## Technologies

Python · Pygame · NumPy

## Background

Naval Postgraduate School · CS3310 AI Basics · 2025

Built on an open-source Pygame TicTacToe framework (MIT License, © Gonçalo Esteves).
Minimax AI implementation added as a course lab assignment.
