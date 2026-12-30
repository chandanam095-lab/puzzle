SLIDING PUZZLE - SHOW HEURISTIC COMPARISON AFTER COMPLETION

WHAT THIS UPDATE CHANGES
- Both A* heuristics are automatically run against the same original scrambled board for each puzzle level.
- The comparison table is kept hidden while the user is solving the puzzle.
- When the user completes the puzzle manually OR presses Solve and the animation completes, the A* comparison report appears below the completion summary.
- The report is based on the original board arrangement, not the partially solved or final board.
- When a new photo/puzzle level loads, the old report is cleared and both heuristics are calculated again for that new level.
- Shuffle creates a new starting arrangement and recalculates both heuristics.
- The "Recalculate heuristic comparison" button reruns both searches for the current level's original starting arrangement.

FILES INCLUDED
- src/views/BoardView.ts
- src/views/ButtonsView.ts
- src/components/BoardNode.ts
- src/components/Solver.ts
- src/utilities/solverWorker.ts
- styles/App.scss

INSTALLATION
1. Make a backup copy of your current project folder.
2. Extract this ZIP.
3. Copy the included src and styles folders into your existing sliding-puzzle-solver project.
4. Choose Replace files when Windows asks.
5. Do not replace package.json, package-lock.json, index.ts, Board.ts, Puzzle.ts, or your image files.
6. Stop the server with Ctrl+C, then run in PowerShell:
   $env:NODE_OPTIONS="--openssl-legacy-provider"
   npm start

HOW TO TEST
1. Load a new puzzle. The app begins calculating both heuristic results in the background.
2. Solve the puzzle manually or click Solve.
3. After the completion message appears, scroll below it to see the A* comparison table.
4. Shuffle or advance to the next picture. The previous report clears and a fresh comparison is prepared for the new starting board.

IMPORTANT
The A* comparison measures algorithm performance (nodes expanded/generated and search execution time). The timer and move counter measure the player's/animated solver's puzzle completion. They are different measurements and are displayed separately.
