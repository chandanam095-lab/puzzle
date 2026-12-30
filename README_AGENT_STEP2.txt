AI PUZZLE AGENT - STEP 2

This update adds a visible AI Puzzle Agent status panel.

The panel displays the agent lifecycle:
1. Observe - reads the current board arrangement.
2. Think - runs the existing A* solver using the selected heuristic.
3. Act - executes the planned moves on the board.
4. Check - reports when the agent reaches the goal.

The existing A* solver, worker, heuristic comparison, puzzle images, timer, moves, and board interface are retained.

HOW TO RUN (Windows PowerShell)
1. Extract this ZIP into a new folder.
2. Open the extracted project folder in VS Code.
3. Open the terminal in the folder that contains package.json.
4. Run: npm install
5. Run: $env:NODE_OPTIONS="--openssl-legacy-provider"
6. Run: npm start

Click Solve. Watch the AI Puzzle Agent panel change from Observe to Think to Act and then Goal reached.

If npm install reports an error, share the full terminal output before continuing.
