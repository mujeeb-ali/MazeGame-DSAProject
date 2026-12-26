<img src=".github/readme-banner.svg" width="100%" alt="Maze Game · Java, Swing, Dijkstra">

# Maze Game

Play a maze with the arrow keys, then let Dijkstra’s algorithm find a shortest path. The Java Swing interface lets you compare your route with the computer’s solution.

![Maze Game](MazeGame.png)

## How a move reaches the screen

Compare a manual route and a solver route on the same level. Watch where the two paths first diverge.

```mermaid
flowchart LR
A[Level] --> B[Maze grid]
B --> C[Arrow keys]
B --> D[Dijkstra solver]
C --> E[Swing display]
D --> E
```

## Run locally

Use a desktop environment and a recent JDK such as Java 21. The keyboard handler uses modern switch syntax.


```sh
git clone https://github.com/mujeeb-ali/MazeGame-DSAProject.git
cd MazeGame-DSAProject
```

```sh
javac *.java
java MazeGame
```

In an IDE, open the repository folder and run the main method in [MazeGame.java](MazeGame.java).

## Play and explore

Choose **Play as Human** to move with the arrow keys. Choose **Let Computer Solve** to watch the solver. Try counting your moves before comparing the two routes.

| Source | What to look for |
| --- | --- |
| [MazeGUI.java](MazeGUI.java) | Mode selection, keyboard input and drawing |
| [DijkstraSolver.java](DijkstraSolver.java) | Shortest-path search |
| [Maze.java](Maze.java) and [Cell.java](Cell.java) | Maze structure and individual cells |
| [Levels.java](Levels.java) | Level definitions |
