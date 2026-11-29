# Repertoire Lab

A single-page chess opening trainer: build White and Black repertoires on a board, let Stockfish expand the lines, and drill them with spaced repetition.

**Use it:** open `index.html` in a browser, or the GitHub Pages site for this repo. No install or build step.

## Features

- **Build** – play moves on the board to add them. You keep exactly one move per position; prepare as many opponent replies as you like. Playing a different move of yours explores it without saving, with a Replace option. Delete a move with everything after it; keep notes per position.
- **Stockfish** – live analysis (top 3 lines, best-move arrow) with one-click "Add".
- **Auto-expand** – from the current position: on your turn add Stockfish's best move (or follow your existing choices); on the opponent's turn add their best replies within a centipawn margin. Settings: plies, replies, margin, engine depth.
- **Train** – the opponent plays your prepared replies (favouring lines with positions due for review); you find your move. Misses come back the same day, hits after 1, 3, 7, 16, 35 days.
- **Library** – export the repertoire as PGN with variations; import PGN (e.g. a Lichess study) with variations and comments.

## Notes

- Your repertoire is saved in your browser's local storage (export a PGN as a backup).
- The engine is Stockfish 10 (asm.js) running in the browser; chess rules from chess.js 0.10.3. Both load from cdnjs.
- Opponent replies are chosen by engine strength, not popularity. Promotions always make a queen.
