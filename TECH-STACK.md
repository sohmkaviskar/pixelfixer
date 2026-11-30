# PixelFixer Technology Stack

PixelFixer combines a **Rust + Tauri v2** native Windows desktop shell with a zero-dependency HTML5/CSS3/JavaScript processing frontend.

---

## 1. Programming Languages

| Language | Role in PixelFixer |
| :--- | :--- |
| **Rust (2021 Edition)** | Powers the native desktop entry point (`src-tauri/src/main.rs`, `src-tauri/src/lib.rs`), Tauri window lifecycle, and build-time asset embedding (`src-tauri/build.rs`). |
| **HTML5** | Defines the semantic application shell (`<main class="app">`, `<section class="stage">`, `<aside class="side">`), `<canvas>` surfaces, form controls, and SVG icons. |
| **CSS3** | Implements the dark-theme design system (`--bg`, `--stage`, `--card`, `--accent`), responsive CSS Grid & Flexbox layout, custom range sliders, magnifier lens styling, and keyframe animations (`@keyframes`). |
| **JavaScript (ES6+)** | Powers all image ingestion, signal-processing grid detection, median-cut color quantization, canvas rendering, code/SVG/PNG/GIF/video generation, and DOM interaction. |

---

## 2. Desktop Framework & Build Tooling

| Tool / Crate | Version / Role |
| :--- | :--- |
| **Tauri v2 (`tauri`, `tauri-build`)** | Native Rust desktop application framework wrapping Windows WebView2 (`wry` / `tao`). |
| **`tauri-cli`** | Orchestrates icon generation (`cargo tauri icon`), development runs (`cargo tauri dev`), and release bundling (`cargo tauri build`). |
| **`serde` / `serde_json`** | Serialization dependencies for the Tauri Rust crate. |
| **NSIS & WiX Toolset** | Invoked by Tauri bundler to produce `PixelFixer_0.1.0_x64-setup.exe` and `PixelFixer_0.1.0_x64_en-US.msi`. |
| **Frontend Bundlers** | None. `dist/index.html` is embedded directly by Tauri with zero Node/Vite build step. |

---

## 3. Libraries & External Assets

- **Third-Party JavaScript Libraries:** None. All image processing, color-space math, rectangle merging, PRNG palette generation, and GIF89a/LZW encoding are self-contained.
- **External Stylesheet (Optional):**
  - **Google Fonts (`Inter` 400, 500, 600):** Loaded via `<link>` for UI typography. Falls back to `-apple-system, BlinkMacSystemFont, "SF Pro Text", "Helvetica Neue", Arial, sans-serif` when offline.

---

## 4. Browser / WebView2 APIs

| API / Capability | Purpose in PixelFixer |
| :--- | :--- |
| **HTML5 Canvas 2D (`CanvasRenderingContext2D`)** | Pixel-data extraction (`getImageData` with `willReadFrequently`), crisp nearest-neighbor rendering (`imageSmoothingEnabled = false`), offscreen buffering, PiP thumbnail rendering, magnifier lens rendering, and PNG export (`canvas.toBlob`). |
| **`CanvasRenderingContext2D.filter`** | Hardware-accelerated blur during `< 3 px` reveal animations and preview frames; falls back to downscale/upscale smoothing when unsupported. |
| **Typed Arrays (`Uint8ClampedArray`, `Int32Array`, `Uint8Array`, `Int16Array`, `Float64Array`)** | High-throughput pixel buffers, 1D edge-energy profiles, 18-bit RGB quantization caches (`qc`), 24-bit color-counting bitsets (`seen`), and LZW hash tables (`LZW`). |
| **File & Drag-and-Drop API (`URL.createObjectURL`, `DataTransfer`)** | Loads local images via `<input type="file">`, drag-and-drop onto the window, and triggers file downloads via temporary `Blob` object URLs. |
| **Clipboard API (`navigator.clipboard.writeText` + `execCommand('copy')` fallback) & `paste` event** | Supports pasting images directly from the clipboard and copying picked hex colors or generated code snippets. |
| **MediaStream & `MediaRecorder` API (`canvas.captureStream(30)`)** | Encodes real-time `WebM` (VP9/VP8) and `MP4` (H.264/AVC) reveal videos directly in WebView2/browser, gated by `MediaRecorder.isTypeSupported()`. |
| **`requestAnimationFrame`** | Debounces slider/palette updates (`schedule()`) and drives both the `1800 ms` main-canvas replay animation and the ~30 fps live preview loop (`pvTick()`). |
| **`ResizeObserver` & `IntersectionObserver`** | `ResizeObserver` recalculates device-pixel-ratio-aware canvas dimensions on window resize; `IntersectionObserver` pauses the preview loop when `#prevCard` is off-screen. |
| **Web Storage (`localStorage`)** | Persists user-saved palettes as JSON under `pixelfixer.savedPalettes`. |
| **Media Query (`prefers-reduced-motion: reduce`)** | Suppresses automatic reveal animations and CSS transitions for accessibility. |

---

## 5. Built-in Algorithms (No External Libraries)

- **1D Comb-Filter Grid Detector (`profiles`, `teeth`, `teethF`, `detect`):** Finds periodic color transitions along X and Y axes to recover fractional or integer pixel sizes and sub-pixel phase offsets.
- **Core-Median Cell Sampler (`sample`, `med`):** Insertion-sorts up to 49 interior samples per cell to eliminate anti-aliasing and compression noise.
- **CIE $L^*a^*b^*$ Perceptual Color Matching (`rgb2lab`, `applyPalette`):** Maps RGB values to CIE $L^*a^*b^*$ for perceptually accurate palette quantization.
- **Median Cut Quantizer (`medianCut`, `extractPalette`):** Recursively splits color boxes along the widest RGB channel weighted by pixel frequency (used for `Auto` palettes and 256-color GIF quantization).
- **Mulberry32 PRNG (`mulberry32`, `genPalette`):** Deterministic seeded color-harmony generator for `Random` palettes.
- **Greedy 2D Rectangle Merger (`mergeRects`):** Merges adjacent matching pixels into maximal rectangles to minimize SVG `<path>` size.
- **GIF89a & LZW Encoder (`gifHeader`, `gifFrame`, `lzwEncode`):** Produces looping animated GIFs in pure JavaScript without WebAssembly or external encoders.

---

## 6. Backend, Database, and AI Services

- **Backend / Database:** None. All processing occurs locally; only saved palettes are persisted client-side via `localStorage`.
- **AI Models / External APIs:** None. While PixelFixer is designed to clean up noisy/blurred AI-generated pixel art, it uses purely deterministic signal and image processing.
