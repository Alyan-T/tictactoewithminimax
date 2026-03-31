# Tic-Tac-Toe: Minimax with Alpha-Beta Pruning

This repository contains a Python implementation of an invincible Tic-Tac-Toe game. It simulates a fully autonomous match between two rational AI agents (MAX and MIN) operating strictly on the **Minimax algorithm** enhanced with **Alpha-Beta Pruning**.

This project was developed as part of an Artificial Intelligence coursework assignment to demonstrate optimal decision-making in zero-sum adversarial search environments.

## Features
Flawless AI: Both agents look ahead to the terminal states of the game, guaranteeing mathematically perfect play (resulting in a guaranteed draw when both play optimally).
Depth-Aware Utility: The evaluation function incorporates search depth, forcing the AI to prioritize the fastest possible wins and the slowest possible losses.
Alpha-Beta Optimization: The algorithm aggressively prunes sub-optimal branches of the game tree. The simulation outputs real-time terminal logs showing exactly where the $\alpha$ and $\beta$ cutoffs occur.
Autonomous Simulation: Includes a game loop that prints the sequence of moves, continuous utility updates, and a final game summary.

## How to Run
Ensure you have Python installed on your system. Run the simulation directly from your terminal:
python tic_tac_toe_minimax.py
