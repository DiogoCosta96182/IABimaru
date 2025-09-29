# Bimaru Solver

An intelligent solver for the Bimaru (Battleship) puzzle implemented using artificial intelligence search algorithms.

## Project Description

This project solves Bimaru puzzles by taking a partially filled board with hints and constraints, then finding the complete solution that satisfies all game rules. The solver uses depth-first tree search with constraint propagation to efficiently explore possible ship placements.

## Features

- **Board Parsing**: Reads board configuration from standard input
- **Constraint Propagation**: Automatically fills water around ships and hints
- **Intelligent Search**: Uses depth-first tree search to find valid solutions
- **Rule Enforcement**: Ensures all Bimaru rules are followed:
  - Correct number and sizes of ships (1 submarine, 2 destroyers, 3 cruisers, 4 patrol boats)
  - Row and column ship count constraints
  - Valid ship placement without adjacency violations
  - Proper handling of given hints (C, T, B, L, R, M)

## Project Structure

├── bimaru.py # Main solver implementation
├── search.py # Search algorithms (A*, BFS, DFS, etc.)
├── utils.py # Utility functions
└── README.md # This file


### Key Components

- **Board Class**: Represents the game board state and handles operations
- **BimaruState Class**: Represents search states during problem solving
- **Bimaru Class**: Defines the problem for search algorithms with actions and goal testing

## Usage

bash
python3 bimaru.py < input_file.txt

#Algorithm
The implementation uses depth-first tree search with:

Action generation based on remaining ships and board constraints

State validation to prune invalid branches

Efficient board representation using NumPy arrays

Water filling optimization to reduce search space

## Requirements
Python 3.x

NumPy

## Authors
103860 Henrique Caroço

96182 Diogo Costa

## Academic Context
This project was developed for the Artificial Intelligence course, demonstrating practical application of state space search and constraint satisfaction problems.
