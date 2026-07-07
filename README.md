# TeqSlice v1.0.0

A Photoshop-style image slicing tool built for game dev and sprite-sheet work — runs entirely offline, no account, no install required (though a native Windows app is also available).

## ✂️ Slicing
- **Slice tool** (`C`) — drag to draw slices, hold Shift for a perfect square
- **Slice Select** (`V`) — move slices, resize via 8 handles, click to select
- **Grid Slice** — cut a whole sheet by row/column count or by exact tile size (with offset + spacing, for padded sprite sheets)
- **Uniform tiles** — force every slice to identical dimensions, trimming any remainder evenly at the edges instead of distributing it unevenly across tiles
- **Divide Slice** — split a selected slice into rows/columns, by count or by pixel size
- **Guides** — drag out from the rulers, snap-drag to reposition, double-click to delete; **Slices from Guides** builds a full grid from wherever you've placed them
- **Snap** — to image edges, other slices, and guides
- Numbered slice badges in row-major order (matches Photoshop's convention)

## 🖼️ Image editing
- **Free Transform** (`T`) — drag handles to resize the image itself, independent of slices; corner = proportional, edge = free, Shift = unlock aspect, Alt = leave slices in place
- **Canvas Size** — crop or expand without resampling, 9-point anchor grid
- **Resize Image** — true pixel rescale with aspect lock and smooth/nearest-neighbor resampling
- **Erase** (`E`) — brush-to-transparent, adjustable size and **feather** (soft or hard edge)
- **Clone Stamp** (`S`) — Alt+Click to set a source point, drag to paint from that offset; live ghost preview shows exactly what will be pasted *before* you click, adjustable size and feather
- **Remove Background** — flood-fills the background color connected to the image's outer edge, leaving the subject untouched (including any same-colored "holes" inside it). Adjustable Tolerance and Feather with a **live preview rendered right on the canvas** before committing — nothing changes until you click Apply

## 📦 Export
- Formats: **PNG, JPEG, WebP, BMP, TGA, TIFF, ICO**, and AVIF where the browser supports encoding it
- Export straight into a folder you pick (native folder picker), as a ZIP, or as a single file
- Bulk exports automatically nest into a subfolder named after the source image
- Filename pattern tokens: `{img} {name} {i} {x} {y} {w} {h}` — use `/` to create subfolders
- Optional `slices.json` with every slice's rect (drop-in for Unity import scripts)
- Scale 0.5×–4×, quality control for lossy formats

## 🗂️ Slice Templates
- Save the current grid setup by name, reapply it to any image in one click
- Auto-detects rows/cols/tile size/uniformity from whatever's currently sliced

## 🔁 Batch Process
- Drop in a whole folder of images, slice every one with the current grid (or a saved template), and export all of them in a single pass
- Per-image progress bar, error collection (one bad file doesn't stop the run)

## 🎞️ Animation Preview
- Press `P` to preview your slices as an animation — Play/Pause, frame-step, adjustable FPS, ping-pong mode, loop toggle
- Non-destructive — reads your current slices without touching anything

## 💾 Save & Load
- **Save Project** — `.teqslice.json`, embeds the image, slices, and guides for later
- **Save** — export the whole working image (including any erasing/cloning/resizing) as a single flattened file
- Full undo/redo, including image-level operations (resize, canvas, transform, erase, clone, background removal)

## 🖥️ Desktop app (Windows)
- Native Electron build with its own title bar, menus, and keyboard shortcuts
- Registers as a selectable option in **Settings → Apps → Default Apps** for PNG, JPG, JPEG, WebP, BMP, GIF, TIFF, and ICO — non-destructively, never overrides your existing defaults on install
- Opens directly into a double-clicked image (file association)
- Auto-updates from GitHub Releases
- `.teqslice` project files open directly in the app

## ⌨️ Shortcuts
```
V / C / T / E / S / H     Select / Slice / Transform / Erase / Clone / Hand
Space                     Hold to pan temporarily
Middle-mouse drag         Pan (any tool)
Alt+Click (Clone)         Set clone source
Del                       Delete selected slice
Ctrl+Z / Ctrl+Shift+Z     Undo / Redo
Ctrl+D                    Duplicate slice
Ctrl+S                    Save project
Ctrl+Shift+S              Save image as
Ctrl+O                    Open image
Ctrl+E                    Export all
P                         Animation preview
0 / 1 / + / -             Fit / 100% / Zoom in / Zoom out
Arrows                    Nudge slice 1px (Shift = 10px)
```

## Known limitations
- Background removal is edge-connected flood-fill, not AI segmentation — works great on flat/near-flat backgrounds (sprite icons, solid-color sheets), won't cleanly separate complex photographic backgrounds
- AVIF export depends on the browser's own encoder support

---
**Assets below:** `TeqSlice-Setup-1.0.0.exe` (Windows installer) · source available in this repo
