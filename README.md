# Starfish Game Assets Hub (跨平台 AI 遊戲素材共享庫)

這個公開 GitHub 儲存庫是 **星光街機引擎 (Starfish Arcade Studio)** 與其他跨平台遊戲引擎（HTML5 Canvas、Phaser、PixiJS、Unity、Godot、Construct 等）共用的 **AI 像素美術素材中心**。

## 內建原創可玩遊戲 / Built-in Playable Games

- **🔪 《剁爆那條魚！星光海產店》(Slice That Catch! — Starfish Kitchen｜奧丁領域繪本版)**
  - 線上直接開玩（GitHub Pages）：`https://snell0804.github.io/starfish-game-assets/slice-that-starfish.html`
  - 單檔原創 HTML5 遊戲：[`slice-that-starfish.html`](./slice-that-starfish.html)
  - 玩法拆解與設計文件（GDD）：[`docs/slice-that-fish-inspired-gdd.md`](./docs/slice-that-fish-inspired-gdd.md)
  - 特色：香草社《奧丁領域》手繪油畫厚塗與羊皮紙繪本美術（21 項全新去背重製素材）、**大體型超靈活 10 種花式閃避魚群**（抬頭閃、抬尾甩、側翻滾、即興跳舞、拱背躲刀、鯉魚躍起、月球漫步、螺旋鑽閃、S形蛇行、翻肚秒彈，採用 8 段精靈彎折動畫）、**隱藏血量與等級制百下命中破防**（隨章節遞增至 100–150 下命中，支援按住疾速連斬）、**全物件即時 2D 多邊形物理切割**（10 種海鮮、8 種香草飯蔬果與彩繪陶瓷檸檬碟皆可層層切碎）、12 章節、12 把解鎖刀具、**我當廚師 vs 我當那條魚** 雙模式、中英雙語與內建 Web Audio 合成音效。

## 目錄結構 / Repository Layout

```text
assets-manifest.json                 # 全平台共用版本化素材清單 (CORS Friendly)
index.html                           # 免後端單檔 AI 素材生成與發布工具 (可開 GitHub Pages)
slice-that-starfish.html             # 原創香草社《奧丁領域》繪本風・全物件物理切割小遊戲
docs/slice-that-fish-inspired-gdd.md # 遊戲玩法拆解與原創設計文件 (GDD)
assets/
  vanillaware-slice/                 # 香草社《奧丁領域》重製素材（21 項：妖精酒館木砧板、雕花菜刀、陶瓷碟、8 種蔬果與 10 種海鮮）
  slice-game/                        # 歷史保留：寫實畫風木紋砧板、檸檬陶瓷碟與 10 種透明去背寫實海鮮素材
  reference/
    starfish-style-ref.png           # 海星國小 16-bit HD 風格參考基準圖
    styles-manifest.json             # 跨平台美術風格參考清單
  <slot>/                            # background | player | enemy | boss | prop | ui
    <targetKey>/                     # 例如 stage_1、hero_starfish、boss_virus
      <assetId>.png                  # 獨立 ID 無損 PNG 素材 (永不覆蓋舊版本)
```

## 跨平台讀取方式 / Cross-Platform Loading

- **Raw JSON Manifest**：
  `https://raw.githubusercontent.com/snell0804/starfish-game-assets/main/assets-manifest.json`
- **jsDelivr CDN Manifest**：
  `https://cdn.jsdelivr.net/gh/snell0804/starfish-game-assets@main/assets-manifest.json`

```js
const manifest = await fetch(
  'https://raw.githubusercontent.com/snell0804/starfish-game-assets/main/assets-manifest.json'
).then((r) => r.json());
console.log(manifest.assets, manifest.activeSelection);
```

### `assets-manifest.json` 格式

```json
{
  "version": 1,
  "repo": "snell0804/starfish-game-assets",
  "branch": "main",
  "updatedAt": "2026-12-23T00:00:00.000Z",
  "assets": [
    {
      "id": "asset_...",
      "slot": "background | player | enemy | boss | prop | ui",
      "targetKey": "stage_1",
      "label": "海星國小紅磚校門 v1",
      "provider": "gemini | openai | openai_compatible | upload",
      "modelUsed": "gemini-nano-banana-2.1",
      "styleMode": "16bit | 8bit | spritesheet",
      "gridCols": 1,
      "gridRows": 1,
      "repoPath": "assets/background/stage_1/asset_....png",
      "rawUrl": "https://raw.githubusercontent.com/snell0804/starfish-game-assets/main/assets/background/stage_1/asset_....png",
      "cdnUrl": "https://cdn.jsdelivr.net/gh/snell0804/starfish-game-assets@main/assets/background/stage_1/asset_....png",
      "source": "github",
      "createdAt": "2026-12-23T00:00:00.000Z"
    }
  ],
  "activeSelection": {
    "background:stage_1": "https://raw.githubusercontent.com/..."
  }
}
```
