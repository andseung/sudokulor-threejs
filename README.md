# Sudokulor Solve Animation

**By Andrea S. Kim** · v. Feb 18, 2026

A real-time, procedural 3D animation built with **HTML and Three.js** that visualizes the solving of a "Sudokulor" puzzle (a Sudoku variant that uses colors instead of numbers, created for my good friend Edwin Lee's online game [Sudokulor](https://sudokulor.io/) ).

This was built as a faster, real-time alternative to a Houdini-rendered animation (which took ~40 minutes to render per puzzle). This version runs instantly in any browser at 60fps and can take **any valid Sudokulor start/complete combination**, not just one hardcoded puzzle.

## What It Does

- Renders an interactive 9×9 grid of rounded, colored cubes floating in space
- Empty cells (shown in white) rotate and cycle through colors sequentially until they land on their solved color
- Cubes rotate on two axes in sequence (default: Z-axis, then X-axis)
- Filled cells (already-solved cells) never move; only the "empty" starting cells animate
- Cubes animate in a wave pattern, starting from the top-left corner and rippling outward based on distance
- All cubes "breathe" (expanding and contracting spacing) in that same wave pattern
- Camera automatically adjusts for desktop, tablet, and mobile (portrait/landscape) so the whole grid stays in view

## How to Use It

### 1. Input your puzzle

Open `index.html` and find the `SUDOKULOR_START` and `SUDOKULOR_COMPLETE` arrays (around **lines 55–75**). These are both 9x9 grids of numbers 0–9:

- `0` = empty cell (shown in white, this cell will animate)
- `1–9` = a solved color already in place (this cell stays static)

```javascript
const SUDOKULOR_START = [
    [2, 7, 0, 3, 1, 0, 0, 5, 0],
    [0, 0, 4, 0, 6, 2, 7, 0, 3],
    // ...continue for all 9 rows
];

const SUDOKULOR_COMPLETE = [
    [2, 7, 6, 3, 1, 4, 9, 5, 8],
    [8, 5, 4, 9, 6, 2, 7, 1, 3],
    // ...continue for all 9 rows, fully solved
];
```

Replace these two arrays with any puzzle/solution pair you want to animate. Both arrays must be 9 rows × 9 columns.

### 2. Set your colors (optional)

The `COLORS` array (around **line 20**) maps values 1–9 to hex colors:

```javascript
const COLORS = [
    0xfd1b1e,  // Red   (1)
    0x44B358,  // Green (2)
    0x2D6BBE,  // Blue  (3)
    0xF6CC3D,  // Yellow (4)
    0xcc79cc,  // Pink  (5)
    0x1a89c1,  // Light Blue (6)
    0xd85d27,  // Orange (7)
    0x9262D5,  // Purple (8)
    0x6d4735,  // Brown (9)
];
```

Swap in your own hex codes (in `0xRRGGBB` format) to match a different color palette. `NULL_COLOR` (just below it) controls the color of empty/unsolved cells.

### 3. View the animation

**Option A — Live link (easiest):**
Just open the GitHub Pages link for this repo in any browser, desktop or mobile:
`https://andseung.github.io/sudokulor-solveAnimation/`

**Option B — Run it locally:**
1. Download or clone this repo
2. Open the folder in VS Code
3. Install the **Live Server** extension
4. Right-click `index.html` → "Open with Live Server"
5. The animation will open in your browser and auto-refresh whenever you edit the code

No build tools, installs, or dependencies required — everything runs off a single `index.html` file with Three.js loaded from a CDN.

## Tuning the Animation

A few other parameters worth knowing about, all near the top of the `<script>` block:

| Parameter | What it controls |
|---|---|
| `CUBE_ANIM_DURATION` | How long each individual cube's rotation takes |
| `FRAMES_BETWEEN_CUBES` | How much delay between each cube starting its wave animation |
| `ROTATION_AXIS_1` / `ROTATION_AXIS_2` | Which axes cubes rotate on, and in what order (prefix with `-` for reverse direction, e.g. `'-z'`) |
| `AXIS_2_START_OFFSET` | Delay before the second rotation axis kicks in |
| `SPACING_MAX_MULTIPLIER` | How far cubes expand outward during the "breathing" effect |
| `SPACING_EXPAND_DURATION` / `SPACING_HOLD_DURATION` / `SPACING_CONTRACT_DURATION` | Timing for the breathing effect's expand/hold/contract phases |

All timing values are in **frames at 60fps** and get converted to seconds automatically.

## Tech Stack

- Plain HTML/JavaScript — no build tools or frameworks
- [Three.js](https://threejs.org/) (r128, loaded via CDN) for all 3D rendering
- Custom rounded-cube geometry (Three.js doesn't include one natively)
- Hosted for free via GitHub Pages
