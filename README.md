# Rust Playground (aka learning is key)

A Rust learning workspace for board games, search algorithms, and classic data structures.

## Board games

Run these commands from the repository root with a current stable Rust toolchain:

```sh
cargo run --release -p board-games
cargo run -p board-games --bin tic-tac-toe
```

The first command opens **Gomoku**. Play on a 15 × 15 board as two humans, against the bot, or with the bot on both sides. Five or more consecutive stones win. The bot uses alpha-beta search, a heuristic evaluation of the board, and a search for forcing lines.

The second command opens **tic-tac-toe**. Play as two humans or against a minimax bot with alpha-beta pruning. The desktop app currently supports those two modes.

## Data structures and algorithms

In `data_structures_algs`, I implemented classic data structures and algorithms in Rust:

- **Stack** with last-in, first-out operations backed by a `Vec`.
- **Queue** with first-in, first-out operations built from two stacks.
- **Singly linked list** with `Box`-owned nodes and push, pop, and peek at both ends.
- **Hash map (`Dictionary`)** with bucket indexing via `DefaultHasher` modulo the bucket count. It handles collisions by separate chaining and checks a load-factor threshold of 0.75 on insert.
- **Binary search tree** with insertion, lookup, deletion, and in-order, pre-order, and post-order traversals.
- **Binary max heap** backed by a `Vec`, with heap construction and heapsort.
- **Trie** for inserting and deleting words, looking up whole words, and checking prefixes.
- **Graph** with weighted edges in directed and undirected graphs. It includes breadth-first search, iterative and recursive depth-first search, topological sorting, and shortest paths via BFS or Dijkstra's algorithm.

The maze solver uses breadth-first search on a grid maze exported by [Maze Generator](https://www.mazegenerator.net/). It writes a new SVG with the solution overlaid in red. The parser expects the format used by the bundled maze.

```sh
cargo run -p data_structures_algs --example maze_solver -- data_structures_algs/data/100x100_maze.svg /tmp/rust-playground-maze-solved.svg
```

<img src="data_structures_algs/data/100x100_maze_solved.svg" width="400" alt="A 100 by 100 maze with its solution drawn in red">

## Tests and roadmap

```sh
cargo test --locked --workspace --all-targets
```

The next game project is a Gomoku bot trained with reinforcement learning. The [roadmap](docs/roadmap.md) tracks that work and improvements to the existing projects.

## Use of AI

I used AI as a tutor and to help write tests. However last improvements in `PR #1` where implemented with some ai coding.
