SLIDING PUZZLE SOLVER - A* HEURISTIC COMPARISON UPDATE

This update adds:
- A heuristic selector for the Solve button (Manhattan Distance or Misplaced Tiles).
- A Compare Both Heuristics button.
- A side-by-side comparison using the exact same starting board.
- Metrics: solution length, expanded nodes, generated nodes, and execution time.
- A more robust A* worker using best-known path costs and stale-queue-entry checks.

HOW TO INSTALL
1. Make a backup copy of your project folder.
2. Extract this ZIP.
3. Copy the included src and styles folders into your existing project folder.
4. Choose Replace files when prompted.
5. In VS Code terminal, stop the old server with Ctrl+C.
6. Run:
   $env:NODE_OPTIONS="--openssl-legacy-provider"
   npm start

The update assumes you already installed the previous multi-image/timer update. It does not replace index.ts, BoardView.ts, Board.ts, PuzzleView.ts, the photos, or package.json.

HOW TO USE
- Choose a heuristic in the dropdown and click Solve to animate its solution.
- Click Compare Both Heuristics to solve a snapshot of the current board with both heuristics and show their metrics. The board itself is not moved by the comparison.
- Shuffle before comparing again if the puzzle is already completed.

NOTES
- Both heuristics are admissible for the standard 3x3 sliding puzzle.
- The number of nodes and runtime depend on the starting arrangement and computer/browser.
- Execution time is measured inside each Web Worker; compare results from the same browser session for a fairer comparison.
