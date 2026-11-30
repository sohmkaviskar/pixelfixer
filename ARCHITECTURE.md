# PixelFixer Architecture

PixelFixer is a **Rust + Tauri v2** desktop application whose UI and image-processing engine are embedded from [`dist/index.html`](dist/index.html) (mirrored in standalone [`PixelFixer.html`](PixelFixer.html)).

---

## 1. Application Directory Structure

```text
PixelFixer/
├── src-tauri/                  # Rust / Tauri v2 desktop backend
│   ├── src/
│   │   ├── main.rs             # Windows GUI subsystem entry point
│   │   └── lib.rs              # Tauri Builder & runtime initialization
│   ├── capabilities/
│   │   └── default.json        # Tauri v2 window capability permissions
│   ├── icons/                  # Generated Windows/macOS/Linux app icons
│   ├── build.rs                # Tauri compile-time resource/schema generator
│   ├── Cargo.toml              # Rust crate manifest & dependencies
│   ├── Cargo.lock              # Locked Rust dependency graph
│   └── tauri.conf.json         # Window geometry, frontendDist, NSIS/MSI bundle config
├── dist/
│   └── index.html              # Embedded frontend loaded by Tauri WebView2
├── releases/
│   ├── PixelFixer.exe          # Standalone Windows portable executable
│   ├── PixelFixer_0.1.0_x64-setup.exe  # NSIS Windows installer
│   └── PixelFixer_0.1.0_x64_en-US.msi  # MSI Windows installer
├── screenshots/
│   └── pixelfixer-ui.jpg       # Application UI screenshot
├── PixelFixer.html             # Standalone browser-runnable single-file copy
├── README.md                   # Project overview, setup, and status
├── FEATURES.md                 # Feature inventory and workflows
├── TECH-STACK.md               # Tech stack and built-in algorithms
└── ARCHITECTURE.md             # Internal architecture and data flow
```

---

## 2. Important Files and Internal Modules

### Rust / Tauri Desktop Layer (`src-tauri/`)
- **`src-tauri/src/main.rs`**: Sets `#![cfg_attr(not(debug_assertions), windows_subsystem = "windows")]` so release builds launch without a console window, and delegates to `pixelfixer_lib::run()`.
- **`src-tauri/src/lib.rs`**: Initializes `tauri::Builder::default()` with `tauri::generate_context!()`, embedding `dist/index.html` and window configuration into the binary.
- **`src-tauri/tauri.conf.json`**: Configures the `1440×900` (min `900×620`) window, points `frontendDist` to `../dist`, and enables `nsis` and `msi` bundle targets.

### Frontend Processing Engine (`dist/index.html` / `PixelFixer.html`, 1,751 lines)

| Section | Line Range | Responsibility |
| :--- | :--- | :--- |
| **CSS Design System & Layout** | `9–287` | Theme tokens, responsive 2-column grid (`.app`, `.stage`, `.side`), card layouts, magnifier lens, animations, and reduced-motion rules. |
| **HTML Workspace & Cards** | `291–439` | Stage (`#empty`, `#work`, `#lens`), sidebar cards (`open`, `q-card`, `mag-card`, `code`, `pal-card`, `exp-card`, `prev-card`), toast, and busy overlay. |
| **Constants, Presets & Blur Helpers** | `442–497` | `PRESETS` palette definitions, bounds (`MIN_P`, `MAX_P`, `MAX_CELLS`, `ANIM_CELLS`, `ANIM_MS`, `BLUR_MAX`), logarithmic slider helpers, and `blurDraw`/`blurPaint`. |
| **Global State (`S`) & Ingestion** | `486–562` | Image loading (`loadFile`, `ingest`), `4096 px` / `1000 px` buffer creation (`S.full`, `S.small`), drag/drop/paste handlers, and sample sprite generator. |
| **Grid & Phase Detection** | `564–679` | Edge-energy profiling (`profiles`, `prep`), comb-filter scoring (`teeth`, `teethF`), and multi-stage period/phase solver (`detect`, `runDetect`). |
| **Sampling & Palette Quantization** | `683–820` | Core-median sampler (`sample`), CIE $L^*a^*b^*$ conversion (`rgb2lab`), Median Cut (`medianCut`, `extractPalette`), and cached quantization (`applyPalette`). |
| **Rendering & Responsive Layout** | `822–888` | Offscreen-to-stage blitting (`paint`, `drawRes`), `requestAnimationFrame` scheduling (`schedule`, `recompute`), and `ResizeObserver`-driven `layout()`. |
| **Replay Animation** | `890–923` | `1800 ms` cubic-eased reveal animation (`replay`, `cancelAnim`) on the main stage canvas. |
| **Controls & Palette UI** | `925–1152` | Slider/number synchronization, palette list DOM diffing (`buildPalList`, `updatePalUI`), Mulberry32 random palettes, `localStorage` persistence, and custom hex editor. |
| **SVG & Code Export** | `1154–1391` | Greedy 2D rectangle merger (`mergeRects`), `buildSVG`, indexed/palette code generators (`buildCSS`, `buildJSON`, `buildCanvas`, `buildText`, `buildPalFile`), and PNG/SVG/code download handlers. |
| **Live Preview & Video/GIF Export** | `1393–1611` | Shared `timeline()` & `renderFrame()`, ~30 fps `pvTick()` loop, `MediaRecorder` WebM/MP4 capture, and custom LZW GIF89a encoder (`lzwEncode`, `gifHeader`, `gifFrame`). |
| **Magnifier Lens & Micro-interactions** | `1613–1749` | Button ripples, floating empty-state squares, and `LENS` rendering/zooming/color-picking (`lensRender`, `lensGrid`, `pickUp`, `putDown`). |

---

## 3. Major Components & State Model

- **`S` (Core Document & Pipeline State):** Source buffers (`full`, `small`, `srcCanvas`), grid parameters (`p`, `detP`, `phx`, `phy`), palette state (`pal`, `n`, `custom`, `autoPal`, `rand`, `seed`, `saved`), and render state (`blur`, `scale`, `final`, `view`, `L`, `animating`, `raf`).
- **`CODE`:** Active code export format (`fmt`).
- **`VID`:** Video export configuration (`fmt`, `res`, `dur`, `busy`).
- **`PV`:** Preview player state (`playing`, `u`, `t0`, `last`, `dirty`, `visible`).
- **`LENS`:** Magnifier state (`on`, `L`, `zoom`, `view`, `grid`, `sx`, `sy`, `rgb`).

---

## 4. Internal Data Flow

```text
  [File / Drop / Paste / Sample]
                │
                ▼
           ingest(src)
     ┌──────────┴──────────┐
     ▼                     ▼
  S.full (<=4096px)    S.small (<=1000px)
     │                     │
     ▼                     │
  detect() ──► S.p, S.detP, S.phx, S.phy
     │                     │
     ▼                     ▼
  recompute()           replay() / pvTick() / exportVideo()
     │                     │
     ├─► sample(S.full)    └─► renderFrame() ──► sample(S.small/full)
     │         │                                       │
     │         ▼                                       ▼
     ├─► currentPalette() ──► applyPalette() ──► paint() / blurPaint()
     │         │
     │         ▼
     └─► S.final ──┬─► drawRes() ──► #res canvas (+ lensRender())
                   ├─► #dlPng / #dlSvg
                   ├─► getCode() ──► #codeBox / #copyCode / #dlCode
                   └─► origSoon() / autoSoon() (300 ms debounced UI updates)
```

---

## 5. API Communication

- **Backend / Network APIs:** None. All image processing, encoding, and file exports run locally inside the Tauri WebView2 process.
- **External Requests:** Only the Google Fonts CSS `<link>` for `Inter` in `<head>`. If offline, the app falls back to system UI fonts with no functional impact.
- **Local Persistence:** `localStorage` under `pixelfixer.savedPalettes`.

---

## 6. Important Technical Decisions

1. **Tauri v2 Native Shell:** Wraps the zero-dependency HTML5/Canvas engine in a ~8.8 MB Rust binary with NSIS and MSI installers, preserving 100% of Canvas 2D / `MediaRecorder` / CSS capabilities without shipping Chromium.
2. **Phase-Anchored Fractional Grid (`phx`, `phy`):** Anchoring the grid by a normalized cell fraction prevents sudden jumps when dragging the `Pixel size` slider and supports non-integer upscale factors.
3. **Logarithmic Slider Mapping (`p2t` / `t2p`):** Maps `0.2–100` logarithmically for fine precision in the `0.2–10` range.
4. **Dual-Resolution Working Buffers (`S.full` vs. `S.small`):** Keeps static exports crisp (`MAX_CELLS = 10M`) while keeping `1800 ms` replay and `30 fps` preview fluid.
5. **18-bit RGB Quantization Cache (`qc`) & Reusable Typed Arrays:** Minimizes garbage collection during real-time slider drags and GIF encoding.
6. **Dual Video Export Strategy (`MediaRecorder` + Custom GIF89a):** Combines hardware-accelerated `WebM`/`MP4` capture with a self-contained pure-JS LZW GIF89a encoder.
