---
name: vanillaware-game-art-studio
description: 將角色原稿、照片或遊戲構想重製為「香草社（Vanillaware）」高品質 2D 手繪油畫／水彩厚塗風格（涵蓋《奧丁領域》、《魔龍寶冠》、《朧村正》、《聖獸之王》、《十三機兵防衛圈》、《格林魔書》六大分支），自動執行純白底保護式去背與角色拆檔（不傷及白衣白鞋與字樣），並遵循獨立 ID 不覆蓋原則，同步歸檔至 Google 雲端硬碟「香草社美術風格參考庫」與 GitHub 跨平台素材庫（snell0804/starfish-game-assets 的 assets-manifest.json 與 styles-manifest.json）。只要使用者要求「香草社畫風重製」、「建立香草社美術參考庫」、「製作香草飯／2.5D 繪本場景」、「去背拆檔歸檔到海星素材庫」或「匯出香草社遊戲美術素材」時立即觸發。
---

# 香草社遊戲美術風格與跨平台素材歸檔技能 (Vanillaware Game Art Studio)

## 1. 香草社六大風格分支與英文提示詞模組

生成前先確認遊戲定位；若使用者尚未決定風格，**一次產出 3～4 種代表分支比稿**供定調：

| 分支代碼 | 代表作品 | 推薦頭身比 | 視覺特色 | 適用場景與題材 |
| :--- | :--- | :---: | :--- | :--- |
| `VW_RPG`（正式立繪首選） | 《聖獸之王 × 奧丁領域》 | 4.5～4.8 頭身 | 細膩暖棕色輪廓線、柔邊油畫水彩漸層、暖金邊緣光、布料皮革層次 | 角色立繪、王道奇幻 RPG、對話頭像 |
| `VW_13S`（校園實機首選） | 《十三機兵防衛圈》 | 5.0～5.5 頭身 | 昭和黃昏逆光（Backlighting）、強烈暖橘光暈（Bloom）、前景剪影 | 校園日常、2.5D 橫向敘事冒險、科幻懸疑 |
| `VW_OS`（童話繪本首選） | 《奧丁領域》 | 3.0～4.0 頭身 | 翠綠童話森林、柔和粉彩寶石色、丁達爾光束與飄浮金色光點 | 可保留原稿 Q 版比例、童話動作 RPG |
| `VW_DC`（古典油畫奇幻） | 《魔龍寶冠》 | 6.0～7.5 頭身 | 巴洛克厚重油畫筆觸、暗金地牢光影、戲劇化誇張體態 | 地下城動作、清版過關、西方奇幻 |
| `VW_MDB`（浮世繪和風） | 《朧村正》 | 5.0～6.0 頭身 | 日本江戶浮世繪構圖、朱紅／靛藍／金箔高對比、櫻花與大浪 | 高速和風動作、東方神怪 |
| `VW_FOOD`（香草飯專精） | 全系列料理 | 實物特寫 | 果凍感通透高光、暖色油脂光澤、熱氣粒子、分階段進食貼圖 | 宿屋／食堂／營火料理、回復與好感系統 |

### 核心風格提示詞片段（英文）

* **`VW_RPG`（聖獸之王 × 奧丁領域厚塗立繪）**：
  `authentic Vanillaware (Odin Sphere & Unicorn Overlord) hand-painted oil-glaze and soft watercolor RPG character art, graceful 4.8-head storybook proportions, delicate warm dark-brown painterly contours, rich soft-edged color blending, warm golden rim highlights, realistic soft cloth folds, jewel-like expressive eyes, NO harsh black cel-shading outlines`
* **`VW_13S`（十三機兵黃昏逆光）**：
  `Vanillaware 13 Sentinels: Aegis Rim hand-painted 2D side-scrolling adventure art style, 5.5-head youthful storybook proportions, delicate soft watercolor and gouache brushwork, dramatic warm amber golden-hour sunset backlighting, luminous sun-flare bloom, atmospheric haze, dark painted foliage silhouettes in the foreground for layered 2.5D depth`
* **`VW_OS`（奧丁領域童話森林）**：
  `Vanillaware Odin Sphere fairy-tale storybook painterly illustration, lush emerald sunlit forest clearing, multi-layered painterly depth, dark botanical leafy silhouettes framing the bottom corners, warm dappled golden sunbeams, floating glowing golden light motes, luminous oil-and-watercolor glaze shading`
* **`VW_FOOD`（香草飯料理質感）**：
  `Vanillaware iconic hand-painted 2D gourmet food art (Odin Sphere / Unicorn Overlord / Muramasa style), glossy warm specular highlights, translucent glistening sauce and melted textures, rich golden-brown and vibrant warm appetizing palette, rising gentle steam wisps, warm wooden tavern table lighting, painterly oil-glaze brushwork`
* **標準負面排除詞（Negative Prompt）**：
  `flat anime cel-shading, thick harsh black outlines, 3D CGI plastic render, photorealistic photo, watermark, UI text box, cropped feet, extra limbs, muddy gray shadows`

---

## 2. 角色重製與一致性鎖定鐵律

1. **多圖參考鎖定（最多 3 張）**：呼叫 `generate_image` 時，一律放入 `[使用者角色原稿, 對應分支的香草社官方角色參考圖, 對應場景或第二角色參考圖]`。
2. **外觀特徵不可遺失**：提示詞中必須逐項鎖定角色關鍵記憶點（例如「海星雙主角」必寫：女孩長波浪深棕髮＋雙側編髮＋棕色復古皮革書包雙手抓背帶；男孩短亂深棕髮＋黑色書包左手插口袋；雙方皆穿綠白配色拉格蘭運動服、胸口清晰直排繁體白字「`海星`」、雙白邊綠長褲、白球鞋）。
3. **兩階段輸出策略**：
   * **階段 A（風格定調比稿）**：輸出帶場景氛圍圖（如 16:9 十三機兵黃昏校門、4:3 奧丁領域森林）與羊皮紙設定稿，供決定方向。
   * **階段 B（遊戲引擎正式母稿）**：**強制指定純白平底**（`completely SOLID PURE WHITE (#FFFFFF) background, NO parchment texture, NO border, NO cast ground shadow, generous spacing between characters, full feet visible with margin`），確保後續去背與拆檔零瑕疵。

---

## 3. 遊戲引擎就緒後製管線（保護式去背＋自動拆檔）

將純白底正式母稿轉為透明 PNG 時，**禁止使用全域色彩替換**（否則會誤刪白袖子、白球鞋、眼白或胸口白色文字）。一律使用「**邊界連通洪水填滿（Exterior Flood-Fill）＋ 1px 邊緣柔化**」：

1. 從圖片四邊向外連通掃描近白像素（`max(255-R, 255-G, 255-B) <= 22`）標記為透明背景，內部白色衣物與文字完全不受影響。
2. 若長髮捲曲處有封閉純白縫隙，僅針對髮絲外圍區域（避開臉部與眼白座標）補點純白（`>= 248`）連通清除。
3. 對緊鄰透明區的 1px 邊緣依明度進行漸進 Alpha 柔化（消除白邊鋸齒）。
4. 雙人圖自動偵測中央全透明垂直溝槽（`42%～58%` 寬度區間）切分，並對單人與雙人圖緊密裁切保留 `24px` 邊距。
5. **視覺驗收強制步驟**：輸出藍灰棋盤格預覽圖並以 `view_file` 目視檢查，確認無漏摳白洞、無誤刪衣物後，才進行雙平台歸檔。

---

## 4. 雙平台雲端素材庫持久化歸檔協議

### 4.1 Google 雲端硬碟（美術參考與備份庫）
使用 `gdrive` CLI 維護（**不得覆蓋或刪除既有資料**）：
* **主資料夾**：`香草社美術風格參考庫_Vanillaware`（ID: `1EoL-PM0vXpQz3HmGJ32Qj3CSGEXJ1B6J`）
  * `00_我的新遊戲_海星主角風格測試`（ID: `1Gd2eVSjYun9Zt3N_sQErdTuUkDMNdunS`）—— 存放原稿、風格比稿、正式重製版與透明去背 PNG
  * `01_角色設計_Characters`（ID: `1DOFOnHBL60KmlAw5sR_QuFKvFq7jP4WV`）
  * `02_食物料理_Food`（ID: `1OKNYPlXLTk6MnxE_FTE3x9U1w48I_I-o`）
  * `03_場景背景_Backgrounds`（ID: `1v0m4jZa4u9ImI01kwFgF26ZGypJDDdeW`）
  * `04_怪物與頭目_Monsters_Bosses`（ID: `1uBW0w5n5vIBLjtlpCMGPtkYlO3Nwh4v0`）
  * `05_UI介面與戰鬥畫面_UI_Gameplay`（ID: `1K7aBmxImzX5feW10AKNF9nfPordBG0Ec`）
  * `06_主視覺與宣傳插畫_KeyArt_Covers`（ID: `1VFX84o_lD20JyRShXzw6Fyc60uiDXXND`）
* 收集外部參考圖時，須先批次下載至 scratch 並製作縮圖聯絡表（Contact Sheet），**目視確認分類正確且非損壞圖片**後再依分類上傳，並附上風格分析指南 Markdown。

### 4.2 GitHub 跨平台遊戲素材庫（`snell0804/starfish-game-assets`）
供 **Starfish Engine Studio**、HTML5 Canvas、Phaser、Godot、Unity 跨平台直接讀取：

1. **無損 PNG 路徑規範**：
   * 遊戲實體素材：`assets/<slot>/<targetKey>/<unique_asset_id>.png`
     * 常用槽位：`player`（如 `hero_starfish`、`hero_starfish_boy`、`hero_starfish_duo`）、`background`、`enemy`、`boss`、`prop`、`ui`、`food`
   * 風格基準圖：`assets/reference/<style-slug>-ref.png`
2. **Manifest 同步更新（永不覆蓋歷史版本）**：
   * 更新根目錄 `assets-manifest.json`：將新獨立 ID 項目附加進 `assets[]`，並更新 `activeSelection["<slot>:<targetKey>"]` 指向最新 Raw URL（`https://raw.githubusercontent.com/snell0804/starfish-game-assets/main/...`）與 jsDelivr CDN URL（`https://cdn.jsdelivr.net/gh/snell0804/starfish-game-assets@main/...`）。
   * 若新增畫風基準圖，附加至 `assets/reference/styles-manifest.json` 的 `styles[]`（**嚴禁刪除或覆蓋既有 `style_starfish_16bit` 等風格**）。
3. **Git 安全推送**：推送前先執行 `git fetch origin && git rebase origin/main`，確認無衝突且保留遠端所有更新後再 `git push origin main`。

---

## 5. 延伸資產擴充路線（香草社完整遊戲資產包）

在主角正式定案並歸檔後，可依此順序持續擴充完整遊戲素材：
1. **三視圖設定稿（正／側／背）**：鎖定背包側面、髮型背面與運動服線條。
2. **角色對話表情差分**：開心、驚訝、害羞、生氣、認真（`512×512` 透明 PNG 或半身立繪）。
3. **2D 骨骼拆件／動作序列**：待機呼吸、走路／跑步、跳躍、互動／攻擊（可搭配 `pixel-game-character-animation` 或 Spine/Live2D 拆件）。
4. **五層 2.5D 視差背景**：前景暗色剪影 → 戰鬥地面 → 中景建築 → 遠景霧化山城 → 光束粒子層。
5. **香草風料理與繪本 UI**：台灣校園營養午餐／小吃香草飯、羊皮紙對話框、雕花血條與道具圖示。
