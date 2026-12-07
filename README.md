# HOP!

Climb out of the volcano before the lava catches you. HOP! is a vertical platformer in Java Swing: jump from rock to rock, grab power-ups, and get your name on the leaderboard.

It follows a university assignment brief ([`rules.txt`](rules.txt), in French), and adds two themes, sound, power-ups and a SQLite leaderboard.

## How to play

| Key | Action |
|---|---|
| ← → | Move left and right |
| ↑ | Jump |

- Rock blocks are one-way. You pass up through them while rising, and land on the top face of the first block you meet when falling.
- The lava keeps rising, so the screen scrolls down and the game gets harder over time. You lose when you touch the bottom of the screen, by falling or by being caught.
- Power-ups last 10 seconds: **double jump** or **speed boost**.
- Pick a theme from the main menu: **Star Wars** (Baby Yoda) or **Japan** (a ninja). Each has its own images, sounds and music.

## How it fits together

```mermaid
flowchart LR
    M["MainMenu<br/>pick a theme"] --> S["Start<br/>enter a username"] --> G["GamePanel<br/>draws and updates the game"]
    G --> F["Field<br/>blocks, scrolling, power-up spawns"]
    G --> A["Axel<br/>jump, gravity, collisions"]
    G --> P["PowerUp<br/>double jump or speed boost"]
    G -->|"touch the bottom"| O["GameOverScreen<br/>score + replay"]
    O -->|"score saved"| L[("results.db<br/>SQLite, top 5")]
    M -->|"scores"| L
```

Per the assignment, the game state updates every 40 ms (25 ticks per second).

## Run it

You need Java 21 or later. The compiled classes and the two libraries (SQLite JDBC and SLF4J) are in the repo, so from the repo root:

```bash
./run.sh
```

To rebuild from source:

```bash
javac -cp "sqlite-jdbc-3.44.1.0.jar:slf4j-api-1.7.36.jar" *.java
./run.sh
```

The leaderboard reads and writes `results.db` in the folder you run from. The code doesn't create the `scores` table, so keep the committed `results.db` (columns `name` and `score`).

## What's in the repo

| Path | What it is |
|---|---|
| `Hop.java` | Entry point (`main`). Owns the game flow, scores and screen changes |
| `MainMenu.java`, `Start.java`, `GameOverScreen.java`, `Leaderboard.java` | The screens |
| `GamePanel.java` | Rendering, sound, keyboard input and the score display |
| `Field.java`, `Block.java` | The volcano and its rock blocks |
| `Axel.java` | The player. `Axel2.java` is a second-player prototype whose controls are commented out |
| `PowerUp.java`, `Theme.java` | Power-ups and the two themes |
| `media/` | Images, sounds and music |
| `hop.jar` | An older build whose entry point is `JJump`. Use `run.sh` instead |
| `README.fr.md` | The original French notes on each class |
