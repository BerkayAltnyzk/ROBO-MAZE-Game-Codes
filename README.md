[robo_maze_comic_readme.md](https://github.com/user-attachments/files/36893866/robo_maze_comic_readme.md)
# BIFF! BAM! BOOM! ROBO MAZE COMIC

A comic-book-themed, algorithm and coding-based maze puzzle game developed for the **Visual Programming** course.

## Table of Contents

1. [Game Description](#1-game-description)
2. [Weekly Task Distribution](#2-weekly-task-distribution)
3. [Gameplay and Core Mechanics (Pseudo-Code)](#3-gameplay-and-core-mechanics)
4. [Web Deployment and Data Storage](#4-web-deployment-and-data-storage)
5. [Game Trailer](#5-game-trailer)
6. [Installation and Running](#installation-and-running)

---

## 1. Game Description

### Game Genre

**ROBO MAZE COMIC** is a hybrid of an **Educational Puzzle** and a **Coding / Programming Game**. Instead of controlling the character directly with arrow keys, players write structured command chains (`MOVE()`, `TURN_RIGHT()`, `REPEAT`, `WHILE`, `IF/ELSE`, `DEF`) to guide a robot through 8x8 mazes to reach the `EXIT` tile.

### Target Audience

* Players aged **10 and above**,
* Middle school, high school, and university students learning programming fundamentals,
* Anyone looking to sharpen their algorithmic thinking and problem-solving skills in an engaging environment.

### Why This Genre Was Chosen

* Unlike traditional reflex-based maze games, it challenges players to rely on **logic, planning, and algorithmic design**.
* In alignment with the Visual Programming course, it turns abstract programming concepts (loops, conditionals, custom methods) into immediate visual feedback (step-by-step robot movement, trail rendering, and wall collision handling).
* The comic book aesthetic (halftone overlays, bold outlines, high-contrast color palette, and stylized Victory / WASTED screens) transforms code writing into a lively arcade-style experience.

### Contributions to the Player

* **Algorithmic Thinking:** Teaches players how to decompose complex navigation problems into smaller, repeatable steps.
* **Core Programming Concepts:** Reinforces sequential execution, fixed loops (`REPEAT`), conditional loops (`WHILE`), branching (`IF / ELSE`), and custom functions (`DEF`).
* **Debugging Skills:** Provides instant feedback on syntax errors, infinite loops, and logical mistakes through error messages and a 3-heart life system.
* **Time and Resource Management:** In *Endless* mode, the 5-minute countdown and limited hearts encourage writing concise and efficient algorithms under pressure.

---

## 2. Weekly Task Distribution

| Week | Completed Tasks | Team Members |
| :--- | :--- | :--- |
| **Week 1** | Project draft, core architecture, 8x8 maze grid structure, and basic command parser setup. | Berkay Kağan Altınyüzük, Hayri Baysal |
| **Week 2** | Visual design (comic-book UI, halftone effects, custom dialogs), code organization, and sound design (`bgm.wav` integration and audio controls). | Berkay Kağan Altınyüzük, Hayri Baysal |
| **Week 3** | Complete overhaul, balancing, and organization of all Campaign stages and the 20-map Endless mode pool. | Berkay Kağan Altınyüzük, Hayri Baysal |
| **Week 4** | Data storage system implementation (`endless_scores.properties`), HTML conversion, web deployment, and general refinements/bug fixes. | Berkay Kağan Altınyüzük, Hayri Baysal |

---

## 3. Gameplay and Core Mechanics

### Game Modes

* **CAMPAIGN:** 4 structured stages with no timer or score pressure, designed for practicing basic movement, loops, and custom `DEF` methods.
* **ENDLESS:** Randomly selects mazes from a pool of 20 medium-difficulty maps. Features a **05:00** countdown timer, **3 hearts**, and awards **+10 SCORE** for every cleared stage.

### Supported Commands

* **Movement:** `MOVE()`, `TURN_RIGHT()`, `TURN_LEFT()`
* **Loops:** `REPEAT(N) { ... }`, `WHILE <CONDITION> { ... }`
* **Conditionals:** `IF <CONDITION> { ... } ELSE { ... }`
  * Sensors: `WALL_AHEAD()`, `FRONT_OPEN()`, `WALL_RIGHT()`, `RIGHT_OPEN()`, `WALL_LEFT()`, `LEFT_OPEN()`, `EXIT_AHEAD()`, `AT_EXIT()`, `!AT_EXIT()`
* **Custom Methods:** `DEF METHOD_NAME() { ... }`

### Core Mechanics (Pseudo-Code)

#### A) Command Parsing and Expansion (`parseCommands` & `expandLines`)

When the player clicks **GO!**, the editor text is parsed into custom method definitions (`DEF`), `REPEAT` blocks are expanded statically, and `IF` / `WHILE` blocks are registered for dynamic runtime evaluation:

```text
FUNCTION parseCommands(rawCode):
    methods = {}
    topLevelLines = []

    FOR EACH line IN splitLines(rawCode):
        IF line starts with "DEF ":
            methodName = extractName(line)
            bodyLines = readBlockUntilMatchingBrace()
            methods[methodName] = bodyLines
        ELSE:
            topLevelLines.add(line)

    executionQueue = []
    expandLines(topLevelLines, methods, executionQueue, depth = 0)
    RETURN executionQueue

FUNCTION expandLines(lines, methods, outQueue, depth):
    IF depth > MAX_CALL_DEPTH (32):
        THROW "RECURSION / TOO DEEP ERROR"

    FOR EACH line IN lines:
        IF line IS basic command (MOVE, TURN_LEFT, TURN_RIGHT):
            outQueue.add(line)
        ELSE IF line starts with "REPEAT(N)":
            expandedLoop = expandLines(loopBody, methods, [], depth + 1)
            REPEAT N TIMES:
                outQueue.addAll(expandedLoop)
        ELSE IF line starts with "WHILE <cond>":
            id = registerWhileLoop(cond, expandLines(loopBody))
            outQueue.add("__WHILE__:" + id)
        ELSE IF line starts with "IF <cond>":
            id = registerIfBranch(cond, expandLines(thenBody), expandLines(elseBody))
            outQueue.add("__IF__:" + id)
        ELSE IF line IS custom method call in methods:
            expandLines(methods[line], methods, outQueue, depth + 1)
```

#### B) Step-by-Step Execution and Dynamic Evaluation (`step`)

A `Timer` (420 ms interval) processes one command per tick. `IF` and `WHILE` markers evaluate the robot's **current position and direction** at runtime and inject the resulting commands into the queue:

```text
FUNCTION step():
    IF stepIndex >= queue.size():
        IF map[robotRow][robotCol] == EXIT:
            handleStageClear()
        ELSE:
            handleAttemptFail("OUT OF COMMANDS")
        RETURN

    cmd = queue[stepIndex++]

    IF cmd starts with "__IF__:":
        branch = getIfBranch(cmd)
        chosenBlock = evaluateCondition(branch.condition) ? branch.thenQueue : branch.elseQueue
        queue.insertAt(stepIndex, chosenBlock)
        step()
        RETURN

    IF cmd starts with "__WHILE__:":
        loop = getWhileLoop(cmd)
        IF evaluateCondition(loop.condition) == TRUE:
            whileStepCounter++
            IF whileStepCounter > MAX_WHILE_STEPS (400):
                handleAttemptFail("INFINITE LOOP LIMIT")
                RETURN
            queue.insertAt(stepIndex, loop.bodyQueue + [cmd])
        step()
        RETURN

    IF cmd == "TURN_RIGHT()":
        robotDir = (robotDir + 1) % 4
    ELSE IF cmd == "TURN_LEFT()":
        robotDir = (robotDir + 3) % 4
    ELSE IF cmd == "MOVE()":
        nextRow, nextCol = calculateNextTile(robotRow, robotCol, robotDir)
        IF isBlocked(nextRow, nextCol):
            handleAttemptFail("CRASHED INTO WALL") // Deducts 1 heart
            RETURN
        robotRow, robotCol = nextRow, nextCol
        visitedTrail.add(robotCol, robotRow)
        IF map[robotRow][robotCol] == EXIT:
            handleStageClear()
```

---

## 4. Web Deployment and Data Storage

In addition to the desktop Java Swing application, the project includes an HTML-converted web version deployed online.

* **Live Web Version:** `[Insert Website URL Here]`

### Stored Data and Selection Rationale

When an *Endless* mode session ends (time expires, hearts reach zero, or the player returns to the menu), the run data is persisted (via `endless_scores.properties` locally and browser/database storage on the web version) and displayed in descending order on the **SCORES** leaderboard (up to 50 entries).

| Field | Data Type / Format | Why It Was Selected |
| :--- | :--- | :--- |
| **`score`** | `int` | Tracks the player's total points (+10 per cleared stage) and serves as the primary ranking metric on the leaderboard. |
| **`stage`** | `int` | Records how far the player progressed in a single run and acts as a secondary tie-breaker when scores are equal. |
| **`timestamp`** | `String` (`yyyy-MM-dd HH:mm`) | Displays when the record was achieved and differentiates newer runs from older ones with identical scores and stages. |

---

## 5. Game Trailer

* **Maximum Duration:** 1.5 Minutes
* **Trailer Link:** `[Insert Trailer Link Here]`

The promotional video clearly demonstrates all required game states:
* [x] **Start / Menu Screen:** Main menu, mode selection (Campaign / Endless), searchable Command Guide, Scores, and Settings.
* [x] **Gameplay Screen:** Writing algorithms (`WHILE`, `IF/ELSE`, `DEF`) in the command editor and watching the robot navigate the maze step by step.
* [x] **Win Screen:** Reaching the `EXIT` tile and triggering the comic-style `CONGRATULATIONS` dialog.
* [x] **Lose Screen:** Losing all hearts or running out of time, triggering the grayscale animated `W A S T E D` screen.

---

## Installation and Running

### Requirements

* **Java Development Kit (JDK) 8** or higher.

### Steps

1. Clone the repository:
   ```bash
   git clone https://github.com/YOUR_USERNAME/YOUR_REPO.git
   cd YOUR_REPO
   ```

2. Compile the source code:
   ```bash
   javac -d bin src/asdfasdf/ComicRobotMazeGame.java
   ```

3. Run the game:
   ```bash
   java -cp bin asdfasdf.ComicRobotMazeGame
   ```

*(Note: Background images `robo_maze.png`, `robo_maze2.png`, `robo_maze3.png` and background music `bgm.wav` are automatically loaded when placed in `src/asdfasdf/` or `assets/`. If omitted, the game falls back cleanly to its built-in comic theme.)*
