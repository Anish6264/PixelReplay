
# PixelReplay

A 16x16 pixel art studio in vanilla HTML, CSS and JavaScript (DOM grid, no canvas). Paint, undo and redo strokes, and watch a time-lapse replay of your drawing.

**Live site:** https://pixelreplay-theta.vercel.app/

## Screen Recording
https://github.com/user-attachments/assets/4092db20-107f-4df0-8abb-cb575a0074e2

## Features
- 16x16 CSS Grid with click and click-and-drag painting, a 16-color palette, a custom color picker, Eraser and Paint Bucket (flood fill)
- Undo / Redo buttons and Ctrl+Z, Ctrl+Y (also Ctrl+Shift+Z)
- Time-lapse Replay at 1x, 2x and 4x; editing is disabled while it plays
- Auto-save to localStorage, plus Clear Board

## Data structures
- `grid`: array of 256 values, each `null` or `'#rrggbb'`
- One stroke (one drag, one fill, or one clear) is one object: `{ type: 'paint' | 'fill' | 'clear', cells: [[index, from, to], ...] }`
- `undoStack` holds strokes in order. `redoStack` holds undone strokes. A new edit sets `redoStack = []`.
- Undo applies `from` values in reverse order. Redo applies `to` values.
- Saved to localStorage: `grid`, `undoStack`, `redoStack`, color and speed.

## Questions
**Q1: dragging across 5 cells, and crossing the same cell twice?**
One object is pushed to `undoStack`: `{ type: 'paint', cells: [[i1, from1, to1], ... five entries] }`. While dragging, `touch()` keeps a `Map` of edits for the current stroke. The first time a cell is touched, its current color is stored as `from`. If the pointer crosses it again, only `to` is updated, so `from` is never overwritten. In `endStroke()`, cells whose `from` equals `to` are dropped, then the stroke is pushed and `redoStack` is cleared.

**Q2: replay source, and changing speed or Clear during replay?**
Replay reads a snapshot of `undoStack` (the strokes that make up the current artwork) and turns it into frames in `startReplay()`. It draws into a temporary `shadow` array and the DOM only, so the real `grid` is never touched. There is no separate log, so undone strokes are not replayed.
- Changing speed: `step()` reads the `speed` variable on every frame, so the new speed applies from the next frame. Nothing restarts.
- Clear Board: `stopReplay()` runs first. It increments `replayToken`, so any pending timeout sees a stale token and exits. It then redraws the real `grid`, and the clear runs normally.

## Notes
- Clear Board is a stroke too, so Undo restores the artwork.
- Pointer capture (`setPointerCapture`) means releasing the mouse outside the grid still ends the stroke cleanly.
- PNG export was left out. The Paint Bucket covers the optional feature.

## Run locally
Open `index.html` in a browser. No build step.
