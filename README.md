# Isometric playground v4 extension

A single-file, zero-dependency **Isometric Tileset Tester & Studio Map Painter** built in pure HTML, Canvas 2D, and Tailwind CSS. Upload any isometric tileset spritesheet, slice it with pixel-level precision, automatically match the isometric projection angle, and paint multi-layer elevated maps right in your browser.

---

## Features

### 1. Tileset Upload & Non-Overlapping Palette
- **Drag & Drop Uploading**: Drop any `PNG`, `JPG`, or `WebP` spritesheet directly onto the canvas, or click **Upload Tileset PNG**.
- **Built-in Starter Demo**: Launches with a procedural isometric tileset and pre-built demo island so you can test painting immediately.
- **Chroma Key (Black BG Remover)**: One-click toggle to strip solid black backgrounds with an adjustable tolerance slider (`1–80`).
- **Scrollable, Non-Overlapping Palette**: Powered by an auto-sizing CSS grid (`32px–96px` thumbnail slider) that handles large tilesets (100+ tiles) cleanly without vertical overlapping.
- **Hide Empty Tiles**: Automatically filters blank/transparent cells from the palette.

### 2. Manual Slicer & Slice Preview Modal
Open the **Slice Preview Modal** from the **Slicer Configuration** panel to visually inspect and fine-tune how your tileset is cut:
- **Cell Dimensions & Offsets**: Manually set `Offset X (px)`, `Offset Y (px)`, `Column Size (px)`, `Row Size (px)`, `Spacing X (px)`, and `Spacing Y (px)`.
- **Live Red Grid Overlay**: Real-time bounding boxes show exactly where each tile will be sliced, with optional highlighting for empty cells.
- **Chroma Key Preview**: Preview background removal directly inside the modal before applying.
- **Zoom Controls**: Switch between `Fit`, `25%`, `50%`, `100%`, and `200%` magnification.
- **Apply Slicer & Clean Empty Tiles**: Syncs all manual slicer settings back to the sidebar and automatically removes empty/transparent tiles from the active palette.

### 3. Render Options: Auto-Match Angle & Vertical Offset Y
Align tiles edge-to-edge regardless of your spritesheet's original projection ratio:
- **Auto-Match Angle & Fit**: Analyzes the active tile's opaque pixel bounds to automatically calculate the ideal isometric angle, sprite scale, and vertical alignment.
- **Quick Angle Presets**: Jump instantly between `2:1 (26.6°)`, `True Iso (30°)`, `Flat (20°)`, and `Steep (35°)`.
- **Isometric Angle (°)**: Fine-tune from `15°` to `45°` (updates both canvas rendering and mouse hit-testing).
- **Sprite Scale (%)**: Scale tile sprites from `50%` to `200%` to lock seamlessly onto the grid diamond.
- **Tile Gap / Spacing Adjust (px)**: Expand or tighten grid spacing (`-40 px` to `+40 px`).
- **Vertical Offset Y (px)**: Shift sprites vertically (`-100 px` to `+100 px`) to align the base of tall props, bridges, or padded tiles cleanly with the grid diamond.
- **Pixel Art Crisp**: Toggle nearest-neighbor rendering for sharp pixel art.
- **Grid & Coordinates**: Toggle wireframe grid lines and `(col, row)` coordinate overlays.

### 4. Multi-Layer & Elevation Painting
- **Dual Layers**: Paint separately on **Ground** and **Overlay** layers (e.g., place wooden bridges, flowers, or props on top of water and grass).
- **Elevation (`-2` to `+4`)**: Raise or lower tiles along the vertical axis with depth-sorted rendering.
- **Full Toolset**: Brush, Eraser, Eyedropper (Pick), Flood Fill, and Pan.
- **Undo / Redo**: Full history stack (`Ctrl+Z` / `Ctrl+Y`).
- **Grid Sizes**: Switch between `8×8`, `12×12`, `16×16`, `20×20`, and `24×24`.

### 5. Save, Load & Export
- **Save / Load JSON**: Export your map layout, grid size, and render settings (including angle, scale, and Vertical Offset Y) as a `.json` file and reload it anytime.
- **Export PNG**: Render your full isometric map onto a transparent PNG ready for mockups or documentation.

---

## Quick Start

1. Download `isometric_playground.html`.
2. Open it directly in any modern web browser (no build step, server, or `npm install` required).
3. Drag and drop your tileset image onto the canvas.
4. Open **Slice Preview Modal**, adjust `Column Size` / `Row Size` / `Spacing` / `Offset`, and click **Apply Slicer & Clean Empty Tiles**.
5. Expand **Render Options** and click **Auto-Match Angle & Fit** (or tweak **Isometric Angle**, **Sprite Scale**, and **Vertical Offset Y** manually).
6. Start painting!

---

## Controls & Keyboard Shortcuts

| Action | Control / Shortcut |
| :--- | :--- |
| **Paint** | Left Click (or drag) |
| **Erase** | Right Click (or `E`) |
| **Pan Camera** | Middle Click, `Space` + Drag, or `H` |
| **Zoom Camera** | Mouse Wheel |
| **Brush Tool** | `B` |
| **Eraser Tool** | `E` |
| **Eyedropper (Pick)** | `I` |
| **Flood Fill Tool** | `G` |
| **Pan Tool** | `H` |
| **Undo / Redo** | `Ctrl+Z` / `Ctrl+Y` |
| **Close Preview Modal** | `Esc` |

---

## License

MIT License — free to use, modify, and share.
