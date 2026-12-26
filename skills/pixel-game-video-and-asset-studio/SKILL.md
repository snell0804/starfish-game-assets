---
name: pixel-game-video-and-asset-studio
description: 將照片、角色描述或劇情腳本轉換為高品質 8-bit / 16-bit 復古像素電玩風格（Pixel Art）的影片/圖片提示詞；整合 NVIDIA MotionBricks、Blender MCP Bridge 與 Retro Diffusion pixel-art-fixer (MIT) 開源管線，並在製作 HTML 遊戲時自動內建「AI 美術升級工作室」：支援自由選擇升級對象、獨立 ID 持久化保存不覆蓋，以及手動切換啟用版本。
---

# 復古電玩像素風與 AI 素材工作室技能 (Pixel Game Video & Asset Studio)

## 1. 核心風格定位與參數預設

根據需求選擇像素精度（未指定時預設使用 **16-bit**，光影與表情層次較佳）：

* **8-bit 模式 (NES / 紅白機風)**：顆粒感大、色盤有限、強烈懷舊感。
  * 關鍵字：`8-bit pixel art retro video game animation, nostalgic NES game aesthetic, chunky square pixels, strictly limited retro color palette`
* **16-bit 模式 (SNES / GBA 超任掌機風)**（預設）：光影細膩、角色表情清晰、動作流暢。
  * 關鍵字：`16-bit pixel art retro video game animation, nostalgic SNES/GBA game aesthetic, crisp square pixels, rich retro color palette, smooth frame-by-frame sprite animation`

---

## 2. 標準提示詞結構公式（影片與圖片通用）

每次生成提示詞（Prompt）時，依序組合以下 6 個模組，並以**英文**輸出給生成模型：

1. **[畫風與規格]**：`{8-bit | 16-bit} pixel art retro video game animation, crisp chunky pixels, no blur, no anti-aliasing`
2. **[遊戲視角與類型]**：
   * 橫向過關／卷軸：`side-scrolling arcade game style`
   * 城鎮探索／教室醫院：`top-down 2D RPG style`
   * 建築立體場景：`isometric pixel art perspective`
3. **[主體與一致性描述]**：完整保留照片特徵、服裝顏色、髮型與眼鏡（圖生影片時明確描述服裝與動作）；若已製作三視圖基準（`TURNAROUND_3V · 1280×720`），一律以三視圖作為多模態參考圖鎖定外觀。
4. **[動作與劇情推進]**：清楚描述「起點 → 過程 → 終點」的連續肢體力學（例如：待機蓄力 → 跨步揮拳／衝刺出招 → 收招慣性與殘影），禁止只寫靜態名詞；Sprite Sheet 強制指定格線（如 `5x2 grid, 10 equal frames left-to-right top-to-bottom`）與單一朝向。
5. **[場景、光影與環境氛圍]**：描述 2.5D 多層視差背景（天空、遠景、中景建築、1.0× 戰鬥地面、近景框景）與光影粒子（丁達爾斜射光束、黃昏暖金、雨夜霓虹、飄落花瓣／落葉），或是純去背綠幕 `solid flat chroma-key green screen background (#00FF00), zero floor shadow, zero grid lines`。
6. **[負面排除詞 Negative Prompt]**：`3D render, realistic photo, blurry, smooth gradient, anti-aliasing, semi-transparent edges, watercolor, oil painting, vector art, mixels, uneven pixel size, text watermark, extra limbs, cropped limbs, grid lines, drop shadow`

---

## 3. 整合開源管線（2D 真像素還原 × 3D 建模 × 即時動作）

### 3.1 Retro Diffusion `pixel-art-fixer`（MIT 開源真像素還原核心）
通用 AI 模型產出的像素圖常帶有非整數偽像素格距（例如 `6.38 px`）、網格漂移、抗鋸齒糊邊與 JPEG 8×8 區塊雜訊。**所有 AI 生成的 2D 像素圖入引擎前皆須先經過 `pixel-art-fixer` 還原為 1× 真像素網格**：

* **本機 Rust 原生高速版（11–24× 速度，優先使用）**：
  ```bash
  # 單張還原為 1:1 原生真像素 PNG
  ~/.local/bin/pixelfixer process input.png output_native.png

  # 批次檢查網格尺寸與參數
  ~/.local/bin/pixelfixer detect input.png
  ```
* **本機 Python 參考版（支援網格疊圖檢視與資料夾 JSON 輸出）**：
  ```bash
  PYTHONPATH=~/.local/share/pixel-art-fixer/python python3 -m pixelfixer.cli input.png --extract out.png --overlay grid.png
  ```
* **瀏覽器零安裝版**：於 `starfish-engine-studio.html` Tab 2（`✂️ AI 去背與規格標準化`）或匯出的 Gemini Canvas HTML 中啟用 **`✨ Pixel Art Fixer 真像素還原`**（綠幕去背 → 三偵測器共識＋跨軸正方保護 → 雙階段結構＋真色還原 → 最近鄰對齊封裝）。
* **重度糊化救援**：若輸入格寬 `< 3 px` 或嚴重扭曲，改用官方免費雲端 Neural 引擎：`https://retrodiffusion.ai/tools/pixel-art-fixer`。
* **顯示鐵律**：進遊戲引擎或瀏覽器一律強制最近鄰取樣（CSS `image-rendering: pixelated`、Canvas `ctx.imageSmoothingEnabled = false`）。

### 3.2 精靈動畫品質驗收與補幀 Skills
* **`pixel-anim-check` / `pixel-animate`**（`Limberpix/frames` MIT）：驗證影格間比例漂移、缺漏部位與動作連貫性並自動修補。
* **`sprite-forge`**（`isabellagreco1997/sprite-forge` MIT）：從單張像素圖延伸生成一致姿勢與精靈表。
* **`ai-sprite-animator`**（`isabellagreco1997/ai-sprite-animator` MIT）：將短 AI 像素動畫影片去背、偵測網格並透過 `pixel-art-fixer` 重建為遊戲精靈表＋時間軸 JSON。
* **`sprite-in-the-round`**（`SoAp9035/sprite-in-the-round` MIT）：將 2D 像素三視圖轉為 3D 體素／網格模型（GLB/OBJ/VOX）。

### 3.3 Blender MCP Bridge（MIT · 105 項工具）與 3D 轉像素管線
當需要精準透視建築、機甲 BOSS 或多角度三視圖基礎模型時：
* 透過 `uvx blender-mcp-bridge serve` 啟動本機 HTTP Streamable MCP（預設 `:8008`，連線 Blender 4.2+ Addon TCP `:8888`）。
* 執行布林或匯出前務必呼叫 `apply_all_modifiers` 與 `apply_transforms`；再用 `generate_views` 產出正／側／背四視角渲染圖，送入 `pixel-art-fixer` 轉為一致比例的 16-bit 像素三視圖。

### 3.4 NVIDIA MotionBricks（SIGGRAPH 2026 · 30 Hz 即時動作生成）
在具備 NVIDIA GPU（Windows／Linux x86-64 + TensorRT）的工作站環境，可用 `NVlabs/motionbricks` 即時生成 30 Hz 連續 3D 骨架動作（0.6–1.9 秒無縫串接），將關鍵影格批次渲染為正交側面剪影序列，再經 `pixel-art-fixer` 轉為 10 幀 `5×2` 像素動作精靈表。

---

## 4. 統一 Sprite Sheet 與場景素材規格表（v2.0）

| 規格代碼 | 用途 | 格線 | 解析度 | 底色規範 | 備註 |
| :--- | :--- | :---: | :---: | :---: | :--- |
| `TURNAROUND_3V` | 主角／怪物／BOSS 三視圖 | 正｜側｜背 | `1280×720` | `#00FF00` | 鎖定後續所有動作 AI 參考 |
| `HERO_10` / `ENEMY_10` | 標準完整動作 | `5×2` (10幀) | `1280×512` | `#00FF00` | 單格 `256×256`、腳底 `Y=89%`、2% 黑框 |
| `SHORT_4` | 格擋／受擊／破壞物 | `4×1` (4幀) | `1024×256` | `#00FF00` | 單格 `256×256` |
| `BOSS_10` | 大型 BOSS 動作 | `5×2` (10幀) | `1600×640` | `#00FF00` | 單格 `320×320`、統一朝左 |
| `SINGLE_512` | 立繪／道具／UI 徽章 | `1×1` | `512×512` | `#00FF00` | 頭像可實底滿版 |
| `BLDG_1024` | 特色建築地標 | `1×1` | `1024×768` | `#00FF00` | 2.5D 微三四分視角、平底 `Y=96%` |
| `BG_1280` / `BG_LAYER` | 2.5D 天空／遠景／中景／近景 | `1×1` | `1280×720` | 實底 / `#00FF00` | 左右無縫拼接 |
| `BG_GROUND` | 2.5D 戰鬥行走地面層 | `1×1` | `1280×360` | 實底 | 清版斜角透視、左右無縫 |
| `BG_VFX` | 光影特效疊層 | `1×1` | `1280×720` | `#000000` | 遊戲內以 `screen` 濾色疊加 |

---

## 5. HTML 遊戲內建「AI 美術升級工作室」強制規範

凡使用本技能製作可玩 HTML 遊戲或引擎工具時，皆須內建或連動 **AI 美術升級工作室**，並嚴格遵守以下三項持久化原則：

1. **自由選擇升級對象**：支援依類別與槽位單獨挑選主角、怪物、BOSS、道具、建築、2.5D 背景層、VFX 或 UI 進行 AI 生成、本地匯入或 `pixel-art-fixer` 真像素修復，無需整包重畫。
2. **獨立 ID 持久化保存不覆蓋**：每次新生成或匯入的素材都必須配發**唯一獨立 ID**（例如 `asset_<objId>_<actId>_<timestamp>`），寫入 `assets-manifest.json`（及本機 IndexedDB / localStorage）的 `assets[]` 歷史陣列中，**絕不刪除或覆蓋先前版本**。
3. **手動切換啟用版本**：透過 `activeSelection[manifestKey] = assetUrl`（或 `assetId`）獨立控制目前遊戲啟用的版本，使用者可隨時在 UI 中瀏覽同槽位的所有歷史版本縮圖，一鍵切換回任意舊版或新版，並透過 `BroadcastChannel`／`postMessage` 即時熱更新進遊戲畫面。
