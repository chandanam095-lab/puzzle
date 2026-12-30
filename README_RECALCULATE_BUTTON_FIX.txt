SLIDING PUZZLE - RECALCULATE HEURISTIC COMPARISON FIX

Purpose of the button:
- Re-runs A* twice: once with Misplaced Tiles and once with Manhattan Distance.
- Both runs use the SAME original scrambled board for the current puzzle.
- It refreshes nodes expanded, nodes generated, solution length, and execution time.
- It does not move tiles or solve the visible board.

Fixes in this update:
- Clicking Recalculate now shows a clear "Recalculating..." message.
- If the puzzle is already completed, the comparison table refreshes when calculation finishes.
- If the puzzle is still in progress, results remain hidden until completion, matching the chosen workflow.
- Recalculation uses the original scrambled arrangement, not the board's partially solved/current state.
- The button is available after completion too.
- The comparison remains in a table and the Next Puzzle button remains manual.

INSTALLATION
1. Back up your current project folder.
2. Extract this ZIP.
3. Copy the included src and styles folders into your existing project.
4. Choose Replace files when prompted.
5. Keep your package.json, package-lock.json, image assets, and other project files.
6. Stop the server with Ctrl+C.
7. In PowerShell run:
   $env:NODE_OPTIONS="--openssl-legacy-provider"
   npm start

EXPECTED BEHAVIOUR
- Before completion: clicking Recalculate shows a calculating/ready status; the result table appears after the puzzle is completed.
- After completion: clicking Recalculate shows "Recalculating..." and then refreshes the comparison table.
- The puzzle board does not move during recalculation.
