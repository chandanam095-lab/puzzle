SLIDING PUZZLE - UNDO / REDO UPDATE

Added:
- Undo button: reverses the most recent valid tile move.
- Redo button: reapplies a move that was undone.
- Supports both manual moves and moves performed by the SOLVE animation.
- Undo/Redo controls are disabled when there is no corresponding move.
- Move count is restored when undoing and updated when redoing.
- If you undo after completing a puzzle, the puzzle reopens and the comparison report is hidden until the puzzle is completed again.
- No page refresh is needed.
- Next Puzzle remains manual; it only loads when clicked.

Install:
1. Back up your existing project folder.
2. Extract this ZIP.
3. Copy the included src and styles folders into your existing project.
4. Choose Replace files when prompted.
5. Keep package.json, package-lock.json, images and other project files.
6. Stop the dev server with Ctrl+C.
7. In PowerShell run:
   $env:NODE_OPTIONS="--openssl-legacy-provider"
   npm start

Test:
- Make 2-3 valid moves.
- Click Undo once or more.
- Click Redo.
- Click Solve and test undo after the solve finishes.
- Complete the puzzle, then click Undo to reopen it.
