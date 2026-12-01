# Maze

An animated maze generator and solver written in Java Swing.

![A solved 30×30 maze](assets/solved.png)

## How it works

- **Generation:** a randomized depth-first search (recursive backtracker) carves a perfect maze, one with exactly one path between any two cells, starting from the top-left corner.
- **Solving:** a depth-first search walks from the top-left entrance (green) to the bottom-right exit (red), drawing each visited cell as it goes. When it reaches the exit, the dead ends are cleared and the final path is highlighted in green.

## Controls

| Control | What it does |
|---|---|
| Rows / Columns | Maze size, from 10×10 up to 100×100 |
| Regenerate Maze | Builds a new maze |
| Solve Maze / Stop Solving | Starts or stops the animated solver |
| Delay | Milliseconds between solver steps (0–100) |

## Run

Requires JDK 8 or newer.

```bash
cd Labirent/src
javac -encoding UTF-8 Grid.java
java Grid
```

The whole program is a single file, [`Labirent/src/Grid.java`](Labirent/src/Grid.java).
