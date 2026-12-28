# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Tetris in vanilla JavaScript + HTML5 Canvas + CSS. No dependencies, no build step, no package.json, no tests, no linter. The README is in Spanish, as are the in-game UI strings (e.g. "PAUSA", "Puntuación", "Reiniciar"); keep new user-facing text in Spanish.

## Running

Open `index.html` directly, or serve statically (e.g. `python3 -m http.server 8000`). There is no test or lint command; verify changes by playing in a browser.

## Architecture

Three files: `index.html` (layout, canvas/HUD/overlay element ids), `style.css`, and `game.js` (all logic, loaded as a classic script with `'use strict'`).

`game.js` is a single global-state module, not a class/component design:

- **State** lives in top-level `let` variables (`board`, `current`, `next`, `score`, `lines`, `level`, `paused`, `gameOver`, `dropInterval`, `dropAccum`, `animId`, ...), all (re)assigned in `init()`. A new game state field must be reset there. Restart reuses `init()`.
- **Board** is a `ROWS×COLS` (20×10) 2D array; `0` = empty, `1..7` = piece type, which also indexes `COLORS` and `PIECES`. Pieces are `{type, shape, x, y}` with `shape` a copied matrix (rotation produces new matrices via `rotateCW`, never mutates `PIECES`).
- **Game loop**: `requestAnimationFrame` → `loop(ts)` accumulates `dropAccum` and applies gravity when it exceeds `dropInterval`, then `draw()`. Pause/game over stop the loop via `cancelAnimationFrame(animId)`; `togglePause` restarts it.
- **Piece lifecycle**: `lockPiece()` = `merge()` → `clearLines()` → `spawn()`. `spawn()` promotes `next`, generates a new one, and calls `endGame()` if the spawn position collides. `clearLines` also owns scoring (`LINE_SCORES[n] * level`), level-up (every 10 lines) and the gravity curve (`dropInterval`, floor 100ms).
- **Input**: one `keydown` listener at the bottom of `game.js` (arrows, X, Space, P). Soft drop awards +1/cell and hard drop +2/cell; `collide()` is the single validity check used by movement, rotation (`tryRotate` with horizontal wall kicks), ghost piece and spawn.
- **Rendering**: `draw()` repaints the board, ghost (alpha 0.2) and current piece each frame; `drawNext()` renders the preview on the separate `next-canvas` only on spawn. `BLOCK` (30px) must stay consistent with the canvas pixel sizes declared in `index.html` (300×600, 120×120).
