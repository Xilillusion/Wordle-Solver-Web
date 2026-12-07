# Wordle Solver Web

A browser-based Wordle assistant that follows precomputed decision trees. Choose a solver, start a game, and click each letter tile to match Wordle's gray, yellow, or green feedback. Submit the feedback to get the next saved guess.

The app does not calculate missing guesses: it follows the selected JSON tree in [`trees/`](./trees/). The selector automatically discovers JSON files named `ModelName-score.json` in `trees/`, using the directory listing when available and the GitHub repository contents API on GitHub Pages. Each tree uses a two-item array for each node: the guess followed by an object mapping feedback results to child nodes. Models are ordered by the numeric score in their filename. The first guess appears automatically; changing the selected model starts a new game with that tree.

<img width="900" height="400" alt="solver_comparison" src="https://github.com/user-attachments/assets/b4c65063-a1a2-4475-9684-f7a0e492ee25" />

## Run locally

The browser must load the decision tree files over HTTP. Do not open `index.html` directly as a `file://` URL.

From the project directory, start Python's built-in web server:

```powershell
python -m http.server 8000
```

Then open <http://localhost:8000> in your browser. Stop the server with `Ctrl+C`.

## Projects

- Decision-tree generators and solver details: [Xilillusion/Wordle-Solver: Bayesian, Minimax and Heuristic solvers for Wordle](https://github.com/Xilillusion/Wordle-Solver)
- This web app: [Xilillusion/Wordle-Solver-Web](https://github.com/Xilillusion/Wordle-Solver-Web)
