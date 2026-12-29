<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./docs/assets/logo-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./docs/assets/logo-light.svg" />
    <img alt="SketchtoolZ" src="./docs/assets/logo-light.svg" height="56" />
  </picture>

  <p><strong>Lightweight, high-responsiveness digital illustration, animation, and pixel art studio for Windows, Linux, and Android.</strong></p>

  <p>
    <a href="https://github.com/greenmachine25/SketchtoolZ-releases/releases/latest">
      <img src="https://img.shields.io/github/v/release/greenmachine25/SketchtoolZ-releases?label=Latest%20Beta&color=0d9488&style=for-the-badge" alt="Latest Beta Release" />
    </a>
    <img src="https://img.shields.io/badge/Platforms-Windows%20%7C%20Linux%20%7C%20Android-1f2937?style=for-the-badge" alt="Windows, Linux, Android" />
    <img src="https://img.shields.io/badge/Status-Public%20Beta-0891b2?style=for-the-badge" alt="Public Beta" />
  </p>

  <p>
    <a href="https://github.com/greenmachine25/SketchtoolZ-releases/releases/latest"><strong>Download Latest Release</strong></a>
    ·
    <a href="https://tealsys.dev/sketchtoolz/"><strong>Homepage</strong></a>
    ·
    <a href="https://tealsys.dev/"><strong>TealSYS Labs</strong></a>
    ·
    <a href="#features">Features</a>
    ·
    <a href="#default-keyboard-shortcuts">Shortcuts</a>
    ·
    <a href="#beta-disclaimer">Beta Disclaimer</a>
    ·
    <a href="#ai-disclosure">AI Disclosure</a>
  </p>
</div>

> [!NOTE]
> **Beta Software Disclaimer**
>
> SketchtoolZ is currently in **beta** and under active development. We are simply trying to build a fast, quality drawing application for artists. This software is provided **"as is"** without warranty of any kind, and we are not responsible or liable for any crashes, bugs, lost work, file corruption, or other issues that may occur while using it. Please keep regular backups of any important artwork.

---

## Downloads

Grab the latest installers and packages from the **[Releases](https://github.com/greenmachine25/SketchtoolZ-releases/releases/latest)** page:

| Platform | File | Notes |
| :--- | :--- | :--- |
| **Windows (64-bit)** | `SketchtoolZ-<version>-win-x64-setup.exe` | Windows 10/11 installer with background update indicator dot and one-click in-place updates. |
| **Linux (x86_64)** | `.AppImage` / `.deb` | Portable AppImage and Debian/Ubuntu package with Wayland and X11 stylus switching. |
| **Android (8.0+)** | `SketchtoolZ-<version>-android-sideload.apk` | Desktop-optimized APK for Android laptops, ChromeOS, DeX, and tablets with visible hardware mouse cursor, keyboard shortcuts, and S-Pen/USI stylus support. |

---

## Features

- **Fast on Huge Canvases**: Draw on canvases up to `100,000 x 100,000 px` while only using memory where you actually paint, keeping large 4K and 8K pieces quick and smooth at every zoom and rotation angle.
- **Per-Document Notes, Reference Viewer & Custom Document Swatches (`Shift+N`)**:
  - Store reference images, bold-formatted text notes, and custom 12-color **Document Swatches** right inside each `.sktz` file.
  - Dock as a full vertical side panel, resize directly under Layers, or pop out into a **Floating / Hovering** window with saved screen position and semi-transparent **Draw-Over** click-through tracing mode.
  - **Alt+Drag / Alt+Wheel** targeted zoom and drag-pan on reference images (saved per file), flip/grayscale toggles, drag-and-drop reference images straight onto the canvas (into a new layer ready to Transform), and sample colors with the magnified **11x11 Eyedropper Loupe** that automatically fills blank Document Swatches.
- **Object-Based Smart Snapping & Shaped Brush Tip Cursors**:
  - Move (`C`) and Transform (`Ctrl+T`) snap cleanly to canvas centers/edges and nearby visible layer centers and sides with crisp live alignment guide lines (hold `Alt` while moving to bypass).
  - Real-time brush cursor outlines match the exact silhouette of built-in and custom brush tips, and custom Start/End tapers smoothly taper strictly along your drawn curve with zero overshoot.
- **Customizable Brushes, Dual Textures & `.sktz-pen` Sharing**:
  - 48 built-in brushes (including **S. Pencil** on `S`, **Airbrush** on `D`, **Fluffy Cloud**, and smooth/textured inking pens like **Rough G-Pen**, **Fude Brush Pen**, **Dry Ink Brush**, **Chalk Inker**, and **Wedge Ink Pen**), 35 tip shapes (including `D. Pencil`, `Chalk`, `Rounded Triangle`, and `Cloud Billow`), and 22 crisp 512x512 seamless surface textures (16 procedural + 6 CC0 scanned surfaces) with **2-Texture Combine** (6 blend modes), Dual Brush tips, and Color Dynamics.
  - **Curved Pressure Splines**, a **Dual-Handle Start/End Taper** slider, scroll-safe pen sliders, custom `.png`/`.bmp` tip and texture uploads (with auto-invert detection), **Edit Brush** in the full Pen Editor, and portable **`.sktz-pen`** export/import (embedding custom tips and textures automatically).
  - **Brush Size Preset Dots** on the slider (right-click to add/delete presets, double-click size readout to type an exact value), double-tap slider values to reset, and **Eraser Pen-Mimic** (`Use negative of current pen`).
  - Smooth arc-length line stabilizer (`0-15` and `S-1` to `S-7` catch-up smoothing), Glazed & Buildup stroke modes, wet-mix blending, smudge, scatter brushes, Screen Eyedropper, and a curated 6-row artist palette.
- **On-Canvas Hot Dial**:
  - Clean translucent rotary donut + filled center circle anchored in the lower-right of the canvas (strictly above the animation timeline).
  - Drag clockwise or counter-clockwise for context-aware controls: dilate/erode active selections when something is selected, or scale brush size while painting. Tap the filled center circle to mimic pressing `Enter`.
  - Dedicated **Hot Dial** tab in Settings to customize size, transparency, corner placement, sensitivity, direction, per-tool ring actions, and center tap action.
- **Animation Timeline & GIF Workflow**:
  - Hideable bottom animation timeline (open/closed state saved per `.sktz` project) with shared layers and independent per-frame artwork, playback, FPS, and loop controls.
  - Right-click **Onion Skin** for customizable Before/After colors, 0-5 frames each way, opacity, and tint toggle.
  - Open animated `.gif` files directly frame-by-frame into the timeline, and export animations as **Spritesheet**, **Animated GIF**, or **Frames (.zip)**.
- **Pro Effects & Adjustments**:
  - **Tone Curve (RGB + Master)** with live histogram, **Color Balance** (Shadows/Midtones/Highlights), **Hue & Levels (`Ctrl+U`)**, **Gradient Map**, and **Palette Helper**.
  - **Bloom / Glow**, **Drop Shadow**, **Gaussian Blur**, **Motion Blur**, **Radial / Zoom & Spin Blur**, **Sharpen (Unsharp Mask)**, **Layer Outline**, **Chromatic Aberration**, **Noise & Texture Library Grain**, **Halftone / Manga Screentone**, and **Color Condenser**.
  - Check **"Apply to All Animation Frames"** in any adjustment popover to apply effects across the active layer on every frame in one Undo step.
- **Multi-Frame Canvas Menu**:
  - Resize Canvas (9-point anchor), Scale Canvas (Nearest Neighbor, Bilinear, Bicubic), Crop to Selection, Trim Transparent Edges, Flip H/V, Rotate 90 CW / 90 CCW / 180, Canvas Background/Paper, Grid Settings, Seamless Tiled Mode, and Canvas Info & DPI across all frames.
- **Dedicated Pixel Art Studio**:
  - Crisp nearest-neighbor previews on canvases `<= 256 px`, dedicated non-AA **Pixel Paint Bucket (`Z`)** with Flood Fill and Fill All + tolerance, zoomed-in integer pixel snapping for Lasso & Rectangle Select, clean 1px pixel-perfect lines, Bayer & Checker dithering, and Color Condenser.
- **Layers, Folders & 15 Blend Modes**:
  - Nested layer folders (`Ctrl+G` group, `Ctrl+Shift+G` ungroup, flatten, drag-and-drop) and `Ctrl`/`Shift` multi-select layers.
  - 15 W3C blend modes (including `Hue`, `Saturation`, `Color` grayscale, and `Luminosity`) with live hover preview, plus inline per-layer Clipping and Alpha Lock icons.
- **Selections, Gradients & Transforms**:
  - **Lasso (`A`)**, **Rectangle Select**, **Magic Wand (`Q`)**, and **Mask Pen (`M`)** with Tolerance, All Layers, `Shift` Add / `Alt` Subtract, Erode/Dilate, Select All (`Ctrl+A`), and Invert (`B`).
  - **Paint Bucket (`Z`)**, **Linear & Radial Gradients (`G`)**, **Move (`C`)** with Object Smart Snapping, **Free Transform (`Ctrl+T`)**, **Perspective**, **Mesh**, and **Liquify Warp**.
- **Drawing Tablets, Touch & Desktop Android**:
  - Works smoothly with Wacom, Huion, XP-Pen, Windows Ink, Linux tablets, and Android laptop/tablet S-Pen and USI styluses with pressure, tilt, twist, palm rejection, right-edge Pan (`↔`/`↕`) & Zoom drag handles, and Auto/GPU/CPU performance modes.
- **Unified File Formats, Smart Startup & Offline Privacy**:
  - Start Screen and New Canvas remember and highlight your last used or saved canvas automatically.
  - Unified **Open File...** for `.sktz`, multi-layer `.psd`, animated `.gif`, `.png`, `.jpg`, `.webp`, `.bmp`, and `.sktz-pen` brush files, plus automatic local crash recovery and full Settings Backup & Sync.
  - 100% offline with no accounts, tracking, or AI training. Desktop checks quietly for new GitHub Releases and shows a small green indicator dot when an update is ready.

---

## Default Keyboard Shortcuts

Every slot in the customizable Tools keypad (defaulting to `1234 / QWER / ASDF / ZXCV`, with expandable rows) supports **spring-loaded shortcuts** (tap to switch permanently, or hold, draw, and release to spring back to your previous tool) and can be rearranged or rebound by double-tapping any slot.

| Key | Action |
| :--- | :--- |
| `1` `2` `3` `4` | Oil Bristle, Z-Pen, Rough Sketch 2B, Watercolor |
| `Q` `W` `E` `R` | Magic Wand, Wet Blender, Hard Eraser, Soft Eraser |
| `A` `S` `D` `F` | Lasso Selection, S. Pencil, Airbrush, Ink Pen |
| `Z` `C` `G` | Paint Bucket (Px Fill in Pixel Art), Move Layer/Selection, Gradient |
| `M` / `B` | Mask Pen / Invert Active Selection |
| `Shift+N` | Toggle Notes & Reference Panel |
| `Space` (hold) | Hand Pan |
| `Alt` + Drag | Targeted Scrubby Zoom (Up = In, Down = Out) |
| `Shift` / `Alt` (in Lasso or Wand) | Add (`+`) / Subtract (`-`) Selection |
| `,` / `.` | Previous / Next Animation Frame |
| `Ctrl+U` | Hue & Levels Adjustment |
| `Ctrl+A` / `Ctrl+D` | Select All / Deselect |
| `Ctrl+G` / `Ctrl+Shift+G` | Group Selected Layers into Folder / Ungroup Folder |
| `Ctrl+T` | Free Transform / Perspective / Mesh / Liquify Warp |
| `Ctrl+Z` / `Ctrl+Y` | Undo / Redo |
| `Ctrl+S` | Save `.sktz` Project |
| `H` / `Shift+X` | Flip Canvas Horizontally / Swap Foreground & Background |
| `[` / `]` | Decrease / Increase Brush Size |
| `Tab` | Toggle Distraction-Free Focus Mode |

---

## Beta Disclaimer

SketchtoolZ is currently in **beta**. We are working to build a reliable, responsive drawing application, and features or file behavior may change between beta updates. By downloading or using SketchtoolZ, you acknowledge that it is provided **"as is"** without warranty of any kind, and that TealSYS Labs is not responsible or liable for any data loss, unexpected behavior, crashes, or damages resulting from its use. Please back up important artwork regularly.

## AI Disclosure

SketchtoolZ is not vibe coded. Every feature, interface, and workflow is completely directed and designed by humans. Our code has been AI assisted for optimizations, security testing, and performance checks, while keeping all functions clear and intentional. Human direction, human creation. Nothing you draw, import, or save in this app is ever fed to AI. SketchtoolZ is simply a specialized, offline tool built for specific kinds of digital artists.

## Contact

Questions, bug reports, or feedback? Contact **TealSYS Labs** at [tealsyslabs@gmail.com](mailto:tealsyslabs@gmail.com).

## Copyright & License

Copyright (c) 2026 **TealSYS Labs**. All rights reserved.

This repository hosts official compiled releases, documentation, and the public showcase page for SketchtoolZ only. No source code is included. The SketchtoolZ software, binaries, and brand assets are proprietary and may not be redistributed, resold, reverse-engineered, or repackaged without written permission.
