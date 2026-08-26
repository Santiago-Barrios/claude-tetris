# [CLAUDE.md](http://CLAUDE.md)

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Vanilla JS Tetris (HTML5 Canvas). No dependencies, no build step, no package manager — `index.html`, `style.css`, `game.js` only.

## Running

Open `index.html` directly in a browser, or serve statically:

```bash
python3 -m http.server 8000
```

There is no build, lint, or test tooling in this repo — verify changes by opening the page and playing.

## Architecture

Everything lives in `game.js` as module-level state + functions (no classes, no build-time modules). Key pieces:

- **Board**: `ROWS × COLS` matrix, each cell `0` (empty) or a color index `1–7`.
- **Pieces**: `PIECES` array of square matrices; `rotateCW` produces a 90° rotation via transpose+reverse. `tryRotate` applies `rotateCW` then attempts wall kicks (`[0, -1, 1, -2, 2]` column offsets) until one doesn't collide.
- **Collision**: `collide(shape, ox, oy)` is the single source of truth for both movement and rotation validity — checks board bounds and existing locked cells.
- **Game loop**: `loop(ts)` runs via `requestAnimationFrame`, accumulates elapsed time in `dropAccum`, and drops the piece one row once `dropAccum >= dropInterval`.
- **Locking**: `lockPiece()` → `merge()` (writes piece into `board`) → `clearLines()` → `spawn()` (promotes `next` to `current`, generates a new `next`; if the new piece immediately collides, calls `endGame()`).
- **Scoring/level**: `LINE_SCORES = [0, 100, 300, 500, 800]` × `level`; level = `floor(lines / 10) + 1`; `dropInterval = max(100, 1000 - (level-1) * 90)`.
- **Rendering**: `draw()` clears and redraws the grid, locked board, ghost piece (`ghostY()` projects straight down, drawn at `globalAlpha = 0.2`), and current piece each frame. `drawNext()` renders the preview canvas separately.

If changing `COLS`, `ROWS`, or `BLOCK` in `game.js`, also update the `#board` canvas `width`/`height` in `index.html` to match (`COLS × BLOCK`, `ROWS × BLOCK`).