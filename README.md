<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./docs/assets/logo-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./docs/assets/logo-light.svg" />
    <img alt="SketchtoolZ" src="./docs/assets/logo-light.svg" height="56" />
  </picture>

  <p><strong>Lightweight, high-responsiveness digital illustration and pixel art studio for Windows, Linux, and Android.</strong></p>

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
    <a href="https://greenmachine25.github.io/SketchtoolZ-releases/"><strong>Homepage</strong></a>
    ·
    <a href="#features">Features</a>
    ·
    <a href="#default-keyboard-shortcuts">Shortcuts</a>
    ·
    <a href="#beta-disclaimer">Beta Disclaimer</a>
  </p>

  <img src="./docs/assets/studio-workspace.png" alt="SketchtoolZ Studio Workspace" width="900" />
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
| **Windows (64-bit)** | `SketchtoolZ-<version>-win-x64-setup.exe` | Windows 10/11 installer with one-click in-app updates via **Check for Updates**. |
| **Linux (x86_64)** | `.AppImage` / `.deb` | Portable AppImage and Debian/Ubuntu package with Wayland and X11 stylus switching. |
| **Android (8.0+)** | `SketchtoolZ-<version>-android-sideload.apk` | Sideloadable test APK (enable *Install unknown apps* on your device). |

---

## Features

- **Sparse Tiled Canvas Engine**: Supports canvases up to `100,000 x 100,000 px`, allocates memory only for painted 256x256 tiles, prunes empty tiles automatically, and uses seam-free viewport stitching for crisp rendering at every zoom and rotation angle.
- **Custom Brush & Texture Engine**:
  - 30 built-in tip shapes with independent width, height, base angle, pen direction (`Fixed`, `Follow Stroke`, `Initial`, `Stylus Tilt`, `Random`), incremental pen turn, flip X/Y jitter, start taper, and custom PNG tip and texture uploads.
  - Full-contrast paper and surface textures (`Height`, `Multiply`, `Subtract`) with scale, depth, contrast, angle, spacing, jitter, canvas-lock, and stroke-ribbon alignment.
  - Both **Glazed** (even stroke opacity cap) and **Buildup** modes, wet-mix blending, smudge, scatter brushes, and live pressure curves for size, opacity, and flow/density.
- **Accurate Stroke Stabilizer**:
  - `0-15` responsive smoothing and `S-1` to `S-7` catch-up S-curve stabilization, time-normalized across 60Hz, 120Hz, and 240Hz+ styluses.
- **Dedicated Pixel Art Workspace**:
  - Binary Bresenham pixel brushes, Pixel-Perfect 1px mode, Bayer 25%/75% and Checker 50% dithering, and pixel shading tools.
- **Multi-Layer Workflow & Folders**:
  - Nested layer folders (`Ctrl+G` to group, `Ctrl+Shift+G` to ungroup, flatten folder, drag-and-drop nesting), `Ctrl` and `Shift` multi-select layers, 11 W3C-accurate blend modes, Alpha Lock, Clipping Masks, and tile-diff Undo/Redo.
- **Selections, Gradients, Effects & Transforms**:
  - **Lasso (`A`)**, **Magic Wand (`Q`)**, and **Mask Pen (`M`)** with `Tolerance`, `All Layers`, `Shift` Add / `Alt` Subtract, **Erode & Dilate**, **Select All (`Ctrl+A`)**, and **Invert (`I`)**.
  - **Paint Bucket (`Z`)**, selection-clipped **Linear & Radial Gradients (`G`)**, **Move (`C`)**, **Gradient Map**, **Hue/Levels**, and **Outline** effects.
  - **Free Transform (`Ctrl+T`)**, **Perspective**, **Bicubic Mesh**, and **Liquify Warp** sculpting.
- **Universal Stylus, Touch & Hardware Acceleration**:
  - Tuned for Windows Ink, WinTab, Linux Wayland and X11/XWayland, and Android S-Pen/USI pens with pressure, tilt, twist, palm rejection, and 2-finger pinch/pan/rotate.
  - Selectable **Auto**, **GPU Assisted**, and **CPU Software** performance modes to match your device's hardware cleanly.
- **Project Formats & Offline Privacy**:
  - Native `.sktz` projects, multi-layer `.psd` Open/Save (preserving layer folders), PNG, JPG, WEBP, BMP, and local crash recovery.
  - 100% offline by default with zero telemetry or tracking. Network access is only used when you manually click **Check for Updates**.

<div align="center">
  <img src="./docs/assets/studio-selections.png" alt="SketchtoolZ Selections, Gradients, and Zoom Handle" width="900" />
</div>

---

## Default Keyboard Shortcuts

All 16 slots in the `1234 / QWER / ASDF / ZXCV` keypad support **spring-loaded shortcuts** (tap to switch permanently, or hold, draw, and release to spring back to your previous tool) and can be rebound by double-tapping any slot.

| Key | Action |
| :--- | :--- |
| `1` `2` `3` `4` | Oil Bristle, Z-Pen, Rough Sketch 2B, Watercolor |
| `Q` `W` `E` `R` | Magic Wand, Wet Blender, Hard Eraser, Soft Eraser |
| `A` `S` `F` | Lasso Selection, Graphite Pencil, Ink Pen |
| `Z` `C` `G` | Paint Bucket, Move Layer/Selection, Gradient |
| `M` / `I` | Mask Pen / Invert Active Selection |
| `Space` (hold) | Hand Pan |
| `Alt` + Drag | Targeted Scrubby Zoom (Up = In, Down = Out) |
| `Shift` / `Alt` (in Lasso or Wand) | Add (`+`) / Subtract (`-`) Selection |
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

SketchtoolZ is currently in **beta**. We are working to build a reliable, responsive drawing application, and features or file behavior may change between beta updates. By downloading or using SketchtoolZ, you acknowledge that it is provided **"as is"** without warranty of any kind, and that the developer is not responsible or liable for any data loss, unexpected behavior, crashes, or damages resulting from its use. Please back up important artwork regularly.

## Copyright & License

Copyright (c) 2026 **cgWorks**. All rights reserved.

This repository hosts official compiled releases, documentation, and the public showcase page for SketchtoolZ only. No source code is included. The SketchtoolZ software, binaries, and brand assets are proprietary and may not be redistributed, resold, reverse-engineered, or repackaged without written permission.
