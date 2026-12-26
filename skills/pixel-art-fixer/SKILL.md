---
name: pixel-art-fixer
description: Recover true pixel-art grids and crisp un-blurred sprites from AI-generated "fake pixel art" (mixels, non-integer scaling, anti-aliasing, JPEG blocks) using the MIT-licensed Retro-Diffusion/pixel-art-fixer pipeline (local Rust binary ~/.local/bin/pixelfixer, Python reference CLI, or Starfish Engine Studio browser JS port).
---

# Pixel Art Fixer Skill (Retro-Diffusion Open-Source Integration)

Use this skill whenever you need to convert AI-generated "fake pixel art" (from Gemini, Midjourney, GPT Image, Flux, or Stable Diffusion) into crisp, true-pixel-grid game assets with exact native pixel dimensions and clean transparent edges.

- **Upstream Open-Source Project**: https://github.com/Retro-Diffusion/pixel-art-fixer
- **License**: MIT License (Copyright © 2026 Astropulse, LLC)
- **Benchmarked Accuracy (`pixel-bench`, 4,300 distorted samples)**: **77% exact native size**, **84% within 1px**, **94% grid alignment** (mean CIELAB ΔE ≈ 1.6).

## Workflow 1 — Pre-Installed Native Rust CLI (Fastest · 11–24× Speedup)

The native Rust binary is compiled and installed at `/home/antigravity/.local/bin/pixelfixer` (source at `/home/antigravity/.local/share/pixel-art-fixer`).

```bash
# Detect + Two-Stage Reconstruct crisp 1:1 native true-pixel PNG (full accuracy mode, default)
~/.local/bin/pixelfixer process input.png output_native.png full

# Fast consensus mode (bounded latency)
~/.local/bin/pixelfixer process input.png output_native.png fast

# Fast batch grid detection (JSON per line)
~/.local/bin/pixelfixer fast img1.png img2.png

# Manual / explicit grid reconstruction (with optional dark-stroke outline protection)
~/.local/bin/pixelfixer recon input.png <step_x> <step_y> <cols> <rows> output_native.png dark
```

## Workflow 2 — Python Reference CLI (With Grid Overlay & Folder JSON)

```bash
PYTHONPATH=/home/antigravity/.local/share/pixel-art-fixer/python python3 -m pixelfixer.cli input.png --extract out.png --overlay grid.png
PYTHONPATH=/home/antigravity/.local/share/pixel-art-fixer/python python3 -m pixelfixer.cli folder/ --json results.json
```

## Workflow 3 — Browser Engine Studio (Zero Install)

In [`starfish-engine-studio.html`](file:///home/antigravity/snell0804/starfish-game-assets/starfish-engine-studio.html):
1. Open **Tab 2 (`✂️ AI 去背與規格標準化`)** and keep **`✨ 啟用 Retro-Diffusion Pixel Art Fixer 真像素還原`** checked.
2. Export either standardized Starfish Sprite Sheet PNG/WebP (`1280×512`, `1024×256`, `1600×640`, `512×512`, `1024×768`, `1280×720`) or **`⬇ 1:1 真像素 PNG`**.
3. Exported **Gemini Canvas Collaborator HTML** also embeds `#chkPixelFix` so Gemini-generated sprites are fixed before saving to GitHub.

## Neural Fallback (For Severely Corrupted Inputs)

If an input has cell size `< 3 px`, severe warp, or extreme mush where deterministic grid recovery cannot lock cleanly, use Retro Diffusion's free hosted Neural engine: https://retrodiffusion.ai/tools/pixel-art-fixer

## Engine Display & Sprite-Sheet Best Practices
- **Always strip green screen (`#00FF00`) before quantization** so background green does not pollute K-Means clusters.
- **Preserve 2% pure-black outlines** (`dark` flag in Rust `recon` / `darkStroke` in Studio).
- **Always render recovered 1× pixel art with nearest-neighbor scaling** (`image-rendering: pixelated` in CSS; `ctx.imageSmoothingEnabled = false` on Canvas).
