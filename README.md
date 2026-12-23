# Starfish Game Assets Hub (跨平台 AI 遊戲素材共享庫)

這個公開 GitHub 儲存庫是 **星光街機引擎 (Starfish Arcade Studio)** 與其他跨平台遊戲引擎（HTML5 Canvas、Phaser、PixiJS、Unity、Godot、Construct 等）共用的 **AI 像素美術素材中心**。

## 目錄結構 / Repository Layout

```text
assets-manifest.json                 # 全平台共用版本化素材清單 (CORS Friendly)
index.html                           # 免後端單檔 AI 素材生成與發布工具 (可開 GitHub Pages)
assets/
  reference/
    starfish-style-ref.png           # 海星國小 16-bit HD 風格參考基準圖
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
