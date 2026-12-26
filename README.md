# Maze Game

Play a maze with the arrow keys, then let Dijkstra’s algorithm find a shortest path. The Java Swing interface lets you compare your route with the computer’s solution.

![Maze Game](MazeGame.png)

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
