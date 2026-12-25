---
name: pixel-art-fixer
description: Recover true pixel-art grids and crisp un-blurred sprites from AI-generated "fake pixel art" (mixels, non-integer scaling, anti-aliasing, JPEG blocks) using the MIT-licensed Retro-Diffusion/pixel-art-fixer pipeline (Python/Rust CLI or Starfish Engine Studio JS port).
---

# Pixel Art Fixer Skill (Retro-Diffusion Open-Source Integration)

Use this skill whenever you need to convert AI-generated "fake pixel art" (from Gemini, Midjourney, GPT Image, Flux, or Stable Diffusion) into crisp, true-pixel-grid game assets with exact native pixel dimensions and clean transparent edges.

- **Upstream Open-Source Project**: https://github.com/Retro-Diffusion/pixel-art-fixer
- **License**: MIT License (Copyright © 2026 Astropulse, LLC)

## Core Algorithm

1. **Multi-Detector Consensus Grid Recovery**:
   - **Banded Autocorrelation (ACF)** on derivative energy profiles (`|d1|` / `|d2|`), using the smallest-qualified-peak rule (`>= 0.78` of best score) to avoid 2× / ½ octave traps.
   - **Run-Length Boundary Combs** detecting spacing between pixel transitions.
   - **Shift Self-Similarity** + aspect-ratio guard to resolve fractional cell sizes (e.g. `6.38px`) and subtle grid drift.
2. **Sub-Pixel Comb Phase + Edge-Snapped Cuts**:
   - Finds optimal `(phaseX, phaseY)` via comb energy sweep with parabolic sub-bin refinement.
   - Snaps interior grid cuts to local `|d1|` maxima within `±0.30 * step` while enforcing `min_gap >= floor(0.55 * step)` to prevent dark sliver tears.
3. **Two-Stage Reconstruction (Crisp Structure + Accurate True Color)**:
   - **Stage 1 (Structure)**: Adaptive K-Means RGB quantization assigns clean flat structure labels per pixel; each cell votes for its winning label (with interior weighting + crisp alpha thresholding + optional dark-stroke 2% outline protection).
   - **Stage 2 (Color)**: Each cell is colored from the **original un-quantized pixels** carrying its winning label, preserving highlights and 1px accents without palette clamping.

## Workflow 1 — Browser Engine Studio (Zero Install)

In [`starfish-engine-studio.html`](../../starfish-engine-studio.html):
1. Open **Tab 2 (`✂️ AI 去背與規格標準化`)** and keep **`✨ 啟用 Retro-Diffusion Pixel Art Fixer 真像素還原`** checked.
2. Click **`🧪 測試 Pixel Art Fixer 範例`** or upload any raw AI-generated sprite sheet.
3. Choose:
   - **偽像素格距偵測模式**: `自動多偵測器共識 (ACF + RunLength + SelfSim)` or manual pixel size (`2–32 px`).
   - **色彩重建模式**: `雙階段真色還原` (recommended — crisp structure + original highlights) or `嚴格調色盤鎖定` (K = 16 / 24 / 32 / 48 / 64).
   - **保護純黑硬框**: preserves Starfish 2.5D 2% pure-black arcade outlines.
4. Export either standardized Starfish Sprite Sheet PNG/WebP (`1280×512`, `1024×256`, `1600×640`, `512×512`, `1024×768`, `1280×720`) or **`⬇ 1:1 真像素 PNG`**.
5. Exported **Gemini Canvas Collaborator HTML** also embeds Pixel Art Fixer (`#chkPixelFix`) so Gemini-generated sprites are automatically fixed before saving to GitHub.

## Workflow 2 — Python / Rust Batch CLI (For Large Asset Folders)

### Python Reference Implementation
```bash
git clone --depth 1 https://github.com/Retro-Diffusion/pixel-art-fixer.git /tmp/pixel-art-fixer
pip install -r /tmp/pixel-art-fixer/python/requirements.txt

# Inspect detected native pixel grid as JSON
PYTHONPATH=/tmp/pixel-art-fixer/python python3 -m pixelfixer.cli input.png

# Reconstruct crisp 1:1 true-pixel PNG (and optional magenta grid overlay)
PYTHONPATH=/tmp/pixel-art-fixer/python python3 -m pixelfixer.cli input.png \
  --extract output_native.png \
  --overlay output_grid.png
```

### Rust Native Core (11–24× Faster, Zero Runtime Dependencies)
```bash
cargo build --release --manifest-path /tmp/pixel-art-fixer/rust/Cargo.toml
/tmp/pixel-art-fixer/rust/target/release/pixelfixer input.png --extract output_native.png
```

## Starfish 2.5D Sprite-Sheet Best Practices
- **Always strip green screen (`#00FF00`) before pixel quantization** so chroma green never consumes K-Means clusters or bleeds into cell votes.
- **Preserve 2% pure-black outlines (`darkStroke = true`)** on characters, enemies, bosses, and props.
- **Use Nearest-Neighbor scaling only** (`imageSmoothingEnabled = false`) when packing recovered 1:1 true-pixel frames into unified sprite sheets.
