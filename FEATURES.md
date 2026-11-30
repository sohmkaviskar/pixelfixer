# PixelFixer Features

All features documented below are verified directly against the implementation in [`dist/index.html`](dist/index.html) (and [`PixelFixer.html`](PixelFixer.html)) and the Rust/Tauri v2 desktop wrapper in [`src-tauri/`](src-tauri/).

---

## 1. Implemented Features

### 1.1 Image Ingestion & Sample Generation
- **Multiple Input Methods:**
  - **File Picker:** `Choose image` (empty state) and `Open image` (sidebar) trigger a hidden `<input type="file" accept="image/*">`.
  - **Drag and Drop:** Window-level `dragover`, `dragleave`, and `drop` handlers highlight the stage and load dropped image files.
  - **Clipboard Paste:** Window-level `paste` listener extracts the first `image/*` item from `clipboardData.items`.
- **Automatic Resolution Scaling:** Images larger than `4096 px` on either dimension are proportionally downscaled to fit within `4096 px` (`S.full`), and a secondary working copy capped at `1000 px` (`S.small`) is generated for smooth animation/preview rendering.
- **Built-in Sample Generator:** Clicking `Try a sample` synthesizes a 16×16 sprite, upscales it by `22.3×` (`357 × 357 px`), applies a `1.6 px` blur, and adds per-channel random noise (`±7` intensity) to simulate degraded/AI-generated pixel art.

### 1.2 Automatic Grid & Phase Detection
- **1D Edge-Energy Profiling (`profiles`, `prep`):** Computes horizontal and vertical adjacent-pixel RGBA L1 differences (subsampled when dimensions exceed `900 px`), applies square-root compression, and subtracts the median noise floor.
- **Multi-Stage Period & Offset Search (`detect`):**
  - Scans candidate periods from `4 px` up to `min(160, floor(min(w, h) / 3))` using a `teeth` comb filter, preferring the largest period within 93% of the top normalized score.
  - Refines the period and sub-pixel offsets (`ox`, `oy`) with linear-interpolated comb scoring (`teethF`).
  - **Integer Snap:** If the refined period is within `3%` of a positive integer (`r >= 1`), snaps `S.p` to `r` and re-optimizes phase offsets.
  - **Fallback Heuristic:** If no strong grid is detected (`T <= 0`, no candidate, or `best.score < 0.5`), falls back to `1` (for images `<= 256 px`) or `max(w, h) / 64`, clamped to `[0.2, 100]`.
- **Phase-Anchored Grid:** Stores `S.phx` and `S.phy` as normalized fractions (`0..1`) of a cell so dragging the pixel size slider keeps the grid anchored smoothly.

### 1.3 Quality & Pixel Sampling Controls
- **Logarithmic Pixel Size Slider (`0.2` – `100`):** Maps `[0, 1000]` slider ticks logarithmically to `[0.2, 100]` (`p2t` / `t2p`) for fine-grained control at small pixel sizes, paired with a numeric input (`step="0.01"`).
- **Reset to Detected Size:** Double-clicking the `Pixel size` label (`#sizeLbl`) resets `S.p` to `S.detP`.
- **Core-Median Cell Sampling (`sample`):** Samples up to a 7×7 grid inside the central 60% of each cell (skipping the outer 20% border when cell size `pe >= 4`) and takes the channel-wise median RGB value. Cells with fewer than 50% opaque pixels (`alpha >= 128`) become transparent.
- **Performance Cap:** Limits total sampled cells to `MAX_CELLS = 10,000,000`; when exceeded, `pe` is raised automatically and a note (`#capNote`) informs the user.
- **Reveal Animation & Replay:**
  - Plays automatically on image load unless `prefers-reduced-motion: reduce` is active.
  - `Replay` button re-triggers the `1800 ms` cubic-eased reveal:
    - If `S.p <= 3`: keeps the final pixel grid and animates blur from `0.045 * W` down to sharp.
    - If `S.p > 3`: interpolates pixel size exponentially from `min(S.p, 1.5)` up to `S.p`.

### 1.4 Palette Management & Color Quantization
- **Perceptual Color Matching (`applyPalette`):** Converts palette colors and sampled cells to CIE $L^*a^*b^*$ (`rgb2lab`) and assigns each opaque cell to the nearest palette color using squared Euclidean distance, accelerated by an 18-bit RGB lookup cache (`qc`).
- **Palette Modes:**
  - **Original colors:** Preserves all sampled colors without quantization. Displays a warning indicator (`⚠`) when distinct colors exceed `256`.
  - **Auto:** Extracts `2`–`64` colors (default `16`) from the sampled cells using Median Cut (`extractPalette` / `medianCut`), updating a live preview swatch after a `300 ms` settle delay.
  - **Random:** Generates deterministic palettes from a 32-bit seed (`mulberry32`) across 6 HSL harmony schemes (analogous, complementary, triadic, tetradic, sequential, split-complementary). Adjusts color count (`2`–`64`) dynamically.
  - **9 Built-in Presets:**
    - `Game Boy` (4 colors)
    - `1-bit` (2 colors)
    - `Gray 4` (4 colors)
    - `CGA` (4 colors)
    - `Apple System` (12 colors)
    - `Arne 16` (16 colors)
    - `Commodore 64` (16 colors)
    - `PICO-8` (16 colors)
    - `Sweetie 16` (16 colors)
  - **Custom Palette (`<details>`):** Native `<input type="color">`, validated hex input (`#RGB` or `#RRGGBB`), clickable swatch chips to remove colors, `Clear` button, and a bulk hex-paste `<textarea>`. Supports up to `64` unique colors; activates automatically once `>= 2` colors are present.
  - **Saved Palettes:** `Save` button stores the active `Auto`, `Random`, or `Custom` palette (`>= 2` colors) in `localStorage` under `pixelfixer.savedPalettes` with auto-numbered names (`Palette 1`, `Palette 2`, ...) and individual `×` delete buttons.

### 1.5 Interactive Magnifier Lens & Color Picker
- **Toggleable Lens (`Pick up magnifier` / `Put it down`):** Replaces the stage cursor with a circular magnifying glass (`Esc` puts it down; touch devices offset the lens above the finger).
- **Zoom & Size Controls:**
  - Zoom range `2×`–`32×` (`step="0.5"`, default `6×`) controllable via slider or mouse wheel over the stage.
  - Lens diameter presets: `S` (`140 px`), `M` (`190 px`), `L` (`250 px`).
- **View & Grid Options:**
  - `Grid`: `On` / `Off` (draws crisp pixel-boundary lines when zoomed in enough: `cell >= 9 * dpr` and `rw <= 120`).
  - `Shows`: `Pixel art` (sampled/quantized output with active cell highlight box) or `Original` (source image with center crosshair).
- **Live HUD & Color Picking:**
  - Floating pill tag above the lens displays the swatch, hex code, `rgb(r, g, b)`, and 1-based cell coordinates (or 0-based source pixel coordinates in `Original` mode).
  - Clicking on the stage picks the color under the lens, displays it in the `#picked` bar, copies the hex code to the clipboard, and offers one-click `Copy` and `Add to palette` (which appends to `Custom` and opens the Custom palette section).

### 1.6 Image & Vector Export
- **Scale Selector:** `1×`, `4×`, `8×`, `16×`, `32×` with live output dimension readout (`#expSize`).
- **Download PNG (`#dlPng`):** Renders `S.final` onto an offscreen canvas with `imageSmoothingEnabled = false` at `cols*scale × rows*scale` (guarded against sizes `> 16384 px` or `> 268,000,000 px²`).
- **Download SVG (`#dlSvg`):** Uses a greedy 2D rectangle merger (`mergeRects`) grouped by color into `<path shape-rendering="crispEdges">` elements. Displays warnings in `#svgHint` for `> 256` colors, estimated size `> 5 MB`, or dimensions `> 8000 px`, and prompts for confirmation before downloading SVGs estimated over `5 MB`.

### 1.7 Code & Palette Export
Supports 8 formats with a live truncated preview (`1,400` chars), `Copy code`, and `Download`:
- **Image formats:**
  - `SVG` (`.svg`)
  - `CSS box-shadow` (`.css`, capped at `16,384` colored pixels)
  - `HTML canvas` (`.html`, run-length-encoded base-36 palette indices)
- **Data formats:**
  - `JSON (indexed)` (`.json`, `name`, `width`, `height`, `transparentIndex: -1`, `palette`, 2D `pixels` array; capped at `100,000` colors)
  - `Text map` (`.txt`, luminance-ordered ASCII/character map with legend; capped at `82` unique colors)
- **Palette formats (sorted darkest to lightest, capped at `4,096` colors):**
  - `.hex` (raw 6-digit hex lines)
  - `.gpl (GIMP)` (GIMP Palette header + RGB/hex entries)
  - `CSS variables` (`-vars.css` `:root` custom properties `--pixel-color-1`, etc.)

### 1.8 Live Preview & Video / GIF Export
- **Looping Preview Canvas (`#pv`):** Renders at ~30 fps when visible (`IntersectionObserver` + `document.hidden` check) using a shared `timeline()` curve (`10%` hold on start, `70%` cubic-eased transition, `20%` hold on result). Includes `Play`/`Pause` and a seek scrubber (`#pvSeek`).
- **Export Settings:**
  - `Format`: `WebM`, `MP4`, `GIF` (WebM/MP4 buttons are disabled automatically if `MediaRecorder.isTypeSupported` returns false).
  - `Size`: `480 px`, `720 px`, `1080 px` (GIF capped at `720 px` max).
  - `Length`: `2 s`, `4 s`, `6 s`.
- **Recording & Encoding:**
  - **WebM / MP4:** Records `canvas.captureStream(30)` in real time via `MediaRecorder` at `6–30 Mbps`.
  - **GIF:** Builds a shared 256-color palette via Median Cut across 6 timeline keyframes, quantizes every frame (`delay = 6` centiseconds), and encodes GIF89a with a custom LZW compressor and `NETSCAPE2.0` infinite-loop block.

---

## 2. Important User Workflows

1. **Quick Pixel-Art Recovery:** Drop/paste an upscaled or blurred image → PixelFixer detects grid size and phase → optionally adjust `Pixel size` or double-click `Pixel size` to reset → export crisp `1×` or scaled `PNG`/`SVG`.
2. **Palette Remapping & Custom Swatch Building:** Open an image → pick `Auto` (adjust `Colors` slider) or a retro preset (e.g., `PICO-8`, `Game Boy`) → optionally `Pick up magnifier` to inspect details and click pixels to `Add to palette` → `Save` custom/auto/random palette for future sessions.
3. **Asset & Code Handoff:** Select `Code format` (`JSON (indexed)`, `HTML canvas`, `CSS box-shadow`, `.gpl`, etc.) → preview snippet → `Copy code` or `Download`.
4. **Before/After Reveal Video:** Tune `Pixel size` and `Palette` → verify transition in the `Preview` card → choose `Format` (`GIF`/`WebM`/`MP4`), `Size`, and `Length` → click `Export video`.

---

## 3. Implementation Status Breakdown

| Category | Status | Notes |
| :--- | :--- | :--- |
| Image input (file, drop, paste, sample) | **Completed** | Fully implemented in `PixelFixer.html`. |
| Grid & phase detection | **Completed** | Includes fallback heuristic and integer-snap refinement. |
| Core-median sampling & CIE $L^*a^*b^*$ quantization | **Completed** | Includes 18-bit cache and `10M` cell cap. |
| Palette presets, Auto, Random, Custom, Saved | **Completed** | Persisted in `localStorage`. |
| Interactive magnifier & color picker | **Completed** | Supports pointer, touch offset, wheel zoom, and `Esc`. |
| PNG, SVG, and 8 code/palette exporters | **Completed** | Includes size/color guardrails and confirmation dialogs. |
| Live preview & GIF89a export | **Completed** | Pure JS LZW encoder, no external dependencies. |
| WebM / MP4 export | **Completed (Browser-dependent)** | Relies on host browser `MediaRecorder` codec support; unsupported formats disable gracefully. |
| Blur fallback for `CanvasRenderingContext2D.filter` | **Completed (Fallback)** | Uses shrink-then-enlarge smoothing when `ctx.filter` is unavailable (e.g., older Safari). |
| Rust / Tauri v2 desktop app (`.exe`, NSIS, MSI) | **Completed** | Packaged in `src-tauri/` with prebuilt binaries in `releases/` (`PixelFixer.exe`, NSIS `.exe` installer, and `.msi` installer). |
| Planned features / roadmap | **None defined** | No `TODO`s or roadmap files exist in the repository. |
