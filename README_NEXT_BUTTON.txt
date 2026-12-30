SLIDING PUZZLE - MANUAL NEXT PUZZLE BUTTON

WHAT THIS UPDATE CHANGES
- After a puzzle is completed, the A* heuristic comparison report appears.
- The Next Puzzle button becomes available immediately.
- The result remains on screen until the user chooses to continue.
- The app never advances automatically.
- The next picture loads only when the user clicks Next Puzzle.
- The last picture displays an all-puzzles-completed message.
- Manual solving and the Solve button use the same completion flow.

INSTALLATION
1. Make a backup copy of your current project folder.
2. Extract this ZIP.
3. Copy the included src and styles folders into your existing project folder.
4. Choose Replace files when Windows asks.
5. Do not replace package.json, package-lock.json, index.ts, Board.ts, Puzzle.ts, or image files.
6. Stop the running server with Ctrl+C.
7. In PowerShell run:
   $env:NODE_OPTIONS="--openssl-legacy-provider"
   npm start

EXPECTED BEHAVIOUR
- Complete one puzzle.
- The comparison report appears.
- Next Puzzle is immediately clickable whenever you decide to continue.
- Until you click it, the completed puzzle and report stay visible.
