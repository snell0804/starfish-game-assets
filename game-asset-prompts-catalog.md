# 星光街機 2D 橫向卷軸清版遊戲 — 基本素材規格與 AI 提示詞總表（免生圖版）

> [!NOTE]
> 本文件依據遊戲引擎與工作室規格自動生成，涵蓋 **7 大分類、每類 10～14 項、共 84 項基本素材**。目前**尚未生成任何圖片**，您可以直接複製下方每項的 **Positive Prompt** 與 **Negative Prompt** 至 Midjourney、GPT Image、Flux、Stable Diffusion 或 Gemini 等任何 AI 生圖工具使用，完成後再匯入工作室對號入座（可一鍵自動綠幕去背並綁定 Key 與連幀 FPS）。

## 分類數量總覽

| 大分類 | 分類代碼 | 項目數量 |
| :--- | :--- | :---: |
| 🥋 控制人物 | `player` | **13** |
| 👾 敵人 | `enemy` | **13** |
| 👑 關卡頭目 | `boss` | **10** |
| 🏛️ 建築物 | `building` | **14** |
| 🌆 背景圖層 | `background` | **10** |
| 🎁 道具與物件 | `prop` | **12** |
| ✨ 特效與 UI | `vfx_ui` | **12** |
| **合計** | **7 大類** | **84** |

## 全域共用 Negative Prompt（所有圖片皆建議附上）

```text
3D render, realistic photo, blurry, smooth gradient, anti-aliasing, watercolor, oil painting, modern vector art, messy pixels, deformed face, text, UI watermark
```

## 替換其他角色／敵人／頭目的外觀描述（供重複套用）

| 類型 | 預設 Key | 名稱 | 建議替換英文外觀描述 (`{ACTOR_DESC}`) |
| :--- | :--- | :--- | :--- |
| `player` | `hero_starfish` | 海星女孩・小星 | `cheerful Taiwanese elementary school girl beat-em-up heroine with long dark brown ponytail and light blue hair tie, emerald green and white track uniform with white stripes, dark backpack, white sneakers` |
| `player` | `hero_martial` | 鐵拳學長・阿龍 | `heroic martial artist youth inspired by Streets of Rage and Warriors of Fate, red headband, sleeveless blue denim jacket, fingerless combat gloves, dark trousers` |
| `player` | `hero_doctor` | 白袍醫師・林醫師 | `heroic Taiwanese doctor in white lab coat over blue medical scrubs, round glasses, glowing cyan headlight band, holding sci-fi plasma syringe blaster` |
| `enemy` | `crab_punk` | 暴走紅蟹兵 | `angry red cartoon street-punk crab monster with boxing claws and bandana` |
| `enemy` | `pencil_ninja` | 疾風鉛筆忍 | `mischievous anthropomorphic yellow pencil ninja wearing a dark scarf` |
| `enemy` | `eraser_brute` | 重裝橡皮擦 | `buff rectangular white and blue school eraser brawler with fierce expression` |
| `enemy` | `octopus_spitter` | 噴墨章魚手 | `grumpy blue octopus street thug ready to shoot dark ink balls` |
| `enemy` | `ruler_knight` | 三角鐵衛士 | `armored cyan set-square ruler warrior with golden trim` |
| `boss` | `boss_virus` | 深淵病毒魔王 | `colossal toxic green and dark purple virus overlord monster with glowing red eyes, sharp fangs, dripping slime, swirling dark tendrils` |
| `boss` | `boss_bully_mech` | 鋼鐵書包大將軍 | `giant mechanical armored school-backpack samurai mech with golden shoulder pads and glowing visor` |

---

## 🥋 控制人物（共 13 項）

> 下列提示詞以預設主體 **海星女孩・小星**（`hero_starfish`）示範；若要生成其他角色／敵人，請直接將英文描述與 Key 前綴替換為上方表格對應項目。

| # | 名稱 | Key | 比例 | 連幀 / FPS | 背景需求 | 中文用途說明 |
| :---: | :--- | :--- | :---: | :---: | :---: | :--- |
| 1 | 海星女孩・單張立繪 | `player:hero_starfish` | `1:1` | 單圖 (1×1) | 綠幕去背 `#00FF00` | 主角標準戰鬥架勢單張立繪，用於角色選擇與圖鑑 |
| 2 | 海星女孩・待機 (站) | `player:hero_starfish_idle` | `16:9` | 4×2 (8 FPS) | 綠幕去背 `#00FF00` | 戰鬥待機呼吸循環 8 格（微屈膝、頭髮與衣角輕晃） |
| 3 | 海星女孩・走路 (走) | `player:hero_starfish_walk` | `16:9` | 4×2 (10 FPS) | 綠幕去背 `#00FF00` | 橫向卷軸平滑走動循環 8 格（踏地、下沉、跨步、抬膝） |
| 4 | 海星女孩・跑步 (跑) | `player:hero_starfish_run` | `16:9` | 5×2 (12 FPS) | 綠幕去背 `#00FF00` | 前傾疾跑衝刺循環 10 格（雙臂擺動、馬尾與披風後飄） |
| 5 | 海星女孩・跳躍／空中踢 | `player:hero_starfish_jump` | `16:9` | 4×2 (10 FPS) | 綠幕去背 `#00FF00` | 起跳蓄力 → 升空 → 最高點飛踢 → 緩衝落地 8 格 |
| 6 | 海星女孩・輕攻擊 (連拳) | `player:hero_starfish_attack_light` | `16:9` | 4×2 (12 FPS) | 綠幕去背 `#00FF00` | 快速 1-2-3 刺拳／直拳／肘擊連段 8 格（帶白色拳風殘影） |
| 7 | 海星女孩・重攻擊 (重擊) | `player:hero_starfish_attack_heavy` | `16:9` | 4×2 (12 FPS) | 綠幕去背 `#00FF00` | 蓄力揮拳或迴旋重踢終結連段 8 格（具強大打擊弧線） |
| 8 | 海星女孩・防禦格擋 | `player:hero_starfish_guard` | `16:9` | 4×1 (8 FPS) | 綠幕去背 `#00FF00` | 雙臂交叉舉起防禦格擋硬直姿態 4 格 |
| 9 | 海星女孩・特殊技 (SP) | `player:hero_starfish_special` | `16:9` | 5×2 (14 FPS) | 綠幕去背 `#00FF00` | 消耗能量發動旋風斬／迴旋腳 10 格（金青色氣勁拖尾） |
| 10 | 海星女孩・必殺動作 (超必殺) | `player:hero_starfish_ultimate` | `16:9` | 5×2 (14 FPS) | 綠幕去背 `#00FF00` | 蹲身聚氣 → 金星光爆 → 全屏級終結打擊 10 格 |
| 11 | 海星女孩・受傷硬直 | `player:hero_starfish_hurt` | `16:9` | 4×1 (10 FPS) | 綠幕去背 `#00FF00` | 遭到攻擊瞬間後仰與硬直僵直 4 格 |
| 12 | 海星女孩・倒地／起身 | `player:hero_starfish_knockdown` | `16:9` | 4×2 (10 FPS) | 綠幕去背 `#00FF00` | 被打飛騰空 → 摔落彈地 → 撐地單膝起身 8 格 |
| 13 | 海星女孩・勝利慶祝 | `player:hero_starfish_victory` | `16:9` | 4×2 (10 FPS) | 綠幕去背 `#00FF00` | 過關後振臂高呼的開心勝利慶祝動作 8 格 |

### 完整提示詞明細

#### 1. 海星女孩・單張立繪 — `player:hero_starfish`
- **用途**：主角標準戰鬥架勢單張立繪，用於角色選擇與圖鑑
- **規格**：比例 `1:1` ｜ 單張靜圖 ｜ 綠幕去背 (`#00FF00`)
```text
16-bit HD pixel art retro SNES/GBA arcade beat-em-up art, crisp square pixels, rich warm palette, no blur, no anti-aliasing. Single centered game sprite: cheerful Taiwanese elementary school girl beat-em-up heroine with long dark brown ponytail and light blue hair tie, emerald green and white track uniform with white stripes, dark backpack, white sneakers, performing: dynamic fighting stance portrait, balanced guard posture, ready for combat, facing right, bold uniform pure-black (#000000) outer silhouette outline (2% of character height), crisp hard edges, zero anti-aliasing halo, solid flat uniform bright neon chroma-key green screen (#00FF00) background, no shadows, no gradients, no grid lines, no text.
```

#### 2. 海星女孩・待機 (站) — `player:hero_starfish_idle`
- **用途**：戰鬥待機呼吸循環 8 格（微屈膝、頭髮與衣角輕晃）
- **規格**：比例 `16:9` ｜ 4×2 連幀 · 8 FPS ｜ 綠幕去背 (`#00FF00`)
```text
16-bit HD pixel art retro SNES/GBA arcade beat-em-up art, crisp square pixels, rich warm palette, no blur, no anti-aliasing. 2D character/effect animation sprite sheet in lossless PNG quality, 8 sequential frames in an exact equal-sized 4x2 grid (left-to-right, top-to-bottom), consistent character scale, feature anchoring, and aligned foot baseline across every frame, at least 15% safety padding per cell, zero cross-cell clipping. Subject & action: cheerful Taiwanese elementary school girl beat-em-up heroine with long dark brown ponytail and light blue hair tie, emerald green and white track uniform with white stripes, dark backpack, white sneakers, performing: relaxed combat idle breathing loop, subtle knee bounce, swaying hair and clothes. All frames uniformly facing right, bold uniform pure-black (#000000) outer silhouette outline (2% of character height), crisp hard edges, zero anti-aliasing halo, solid flat uniform bright neon chroma-key green screen (#00FF00) background, no shadows, no gradients, no grid lines, no text.
```

#### 3. 海星女孩・走路 (走) — `player:hero_starfish_walk`
- **用途**：橫向卷軸平滑走動循環 8 格（踏地、下沉、跨步、抬膝）
- **規格**：比例 `16:9` ｜ 4×2 連幀 · 10 FPS ｜ 綠幕去背 (`#00FF00`)
```text
16-bit HD pixel art retro SNES/GBA arcade beat-em-up art, crisp square pixels, rich warm palette, no blur, no anti-aliasing. 2D character/effect animation sprite sheet in lossless PNG quality, 8 sequential frames in an exact equal-sized 4x2 grid (left-to-right, top-to-bottom), consistent character scale, feature anchoring, and aligned foot baseline across every frame, at least 15% safety padding per cell, zero cross-cell clipping. Subject & action: cheerful Taiwanese elementary school girl beat-em-up heroine with long dark brown ponytail and light blue hair tie, emerald green and white track uniform with white stripes, dark backpack, white sneakers, performing: smooth 8-frame side-view walk cycle: contact, down, passing, and high-point steps. All frames uniformly facing right, bold uniform pure-black (#000000) outer silhouette outline (2% of character height), crisp hard edges, zero anti-aliasing halo, solid flat uniform bright neon chroma-key green screen (#00FF00) background, no shadows, no gradients, no grid lines, no text.
```

#### 4. 海星女孩・跑步 (跑) — `player:hero_starfish_run`
- **用途**：前傾疾跑衝刺循環 10 格（雙臂擺動、馬尾與披風後飄）
- **規格**：比例 `16:9` ｜ 5×2 連幀 · 12 FPS ｜ 綠幕去背 (`#00FF00`)
```text
16-bit HD pixel art retro SNES/GBA arcade beat-em-up art, crisp square pixels, rich warm palette, no blur, no anti-aliasing. 2D character/effect animation sprite sheet in lossless PNG quality, 10 sequential frames in an exact equal-sized 5x2 grid (left-to-right, top-to-bottom), consistent character scale, feature anchoring, and aligned foot baseline across every frame, at least 15% safety padding per cell, zero cross-cell clipping. Subject & action: cheerful Taiwanese elementary school girl beat-em-up heroine with long dark brown ponytail and light blue hair tie, emerald green and white track uniform with white stripes, dark backpack, white sneakers, performing: energetic 10-frame forward-leaning sprint cycle, arms pumping, hair and clothes streaming behind. All frames uniformly facing right, bold uniform pure-black (#000000) outer silhouette outline (2% of character height), crisp hard edges, zero anti-aliasing halo, solid flat uniform bright neon chroma-key green screen (#00FF00) background, no shadows, no gradients, no grid lines, no text.
```

#### 5. 海星女孩・跳躍／空中踢 — `player:hero_starfish_jump`
- **用途**：起跳蓄力 → 升空 → 最高點飛踢 → 緩衝落地 8 格
- **規格**：比例 `16:9` ｜ 4×2 連幀 · 10 FPS ｜ 綠幕去背 (`#00FF00`)
```text
16-bit HD pixel art retro SNES/GBA arcade beat-em-up art, crisp square pixels, rich warm palette, no blur, no anti-aliasing. 2D character/effect animation sprite sheet in lossless PNG quality, 8 sequential frames in an exact equal-sized 4x2 grid (left-to-right, top-to-bottom), consistent character scale, feature anchoring, and aligned foot baseline across every frame, at least 15% safety padding per cell, zero cross-cell clipping. Subject & action: cheerful Taiwanese elementary school girl beat-em-up heroine with long dark brown ponytail and light blue hair tie, emerald green and white track uniform with white stripes, dark backpack, white sneakers, performing: crouch anticipation, upward leap, mid-air flying jump kick at apex, cushioned landing. All frames uniformly facing right, bold uniform pure-black (#000000) outer silhouette outline (2% of character height), crisp hard edges, zero anti-aliasing halo, solid flat uniform bright neon chroma-key green screen (#00FF00) background, no shadows, no gradients, no grid lines, no text.
```

#### 6. 海星女孩・輕攻擊 (連拳) — `player:hero_starfish_attack_light`
- **用途**：快速 1-2-3 刺拳／直拳／肘擊連段 8 格（帶白色拳風殘影）
- **規格**：比例 `16:9` ｜ 4×2 連幀 · 12 FPS ｜ 綠幕去背 (`#00FF00`)
```text
16-bit HD pixel art retro SNES/GBA arcade beat-em-up art, crisp square pixels, rich warm palette, no blur, no anti-aliasing. 2D character/effect animation sprite sheet in lossless PNG quality, 8 sequential frames in an exact equal-sized 4x2 grid (left-to-right, top-to-bottom), consistent character scale, feature anchoring, and aligned foot baseline across every frame, at least 15% safety padding per cell, zero cross-cell clipping. Subject & action: cheerful Taiwanese elementary school girl beat-em-up heroine with long dark brown ponytail and light blue hair tie, emerald green and white track uniform with white stripes, dark backpack, white sneakers, performing: snappy 1-2-3 arcade jab-cross-elbow combo with crisp white punch motion smears. All frames uniformly facing right, bold uniform pure-black (#000000) outer silhouette outline (2% of character height), crisp hard edges, zero anti-aliasing halo, solid flat uniform bright neon chroma-key green screen (#00FF00) background, no shadows, no gradients, no grid lines, no text.
```

#### 7. 海星女孩・重攻擊 (重擊) — `player:hero_starfish_attack_heavy`
- **用途**：蓄力揮拳或迴旋重踢終結連段 8 格（具強大打擊弧線）
- **規格**：比例 `16:9` ｜ 4×2 連幀 · 12 FPS ｜ 綠幕去背 (`#00FF00`)
```text
16-bit HD pixel art retro SNES/GBA arcade beat-em-up art, crisp square pixels, rich warm palette, no blur, no anti-aliasing. 2D character/effect animation sprite sheet in lossless PNG quality, 8 sequential frames in an exact equal-sized 4x2 grid (left-to-right, top-to-bottom), consistent character scale, feature anchoring, and aligned foot baseline across every frame, at least 15% safety padding per cell, zero cross-cell clipping. Subject & action: cheerful Taiwanese elementary school girl beat-em-up heroine with long dark brown ponytail and light blue hair tie, emerald green and white track uniform with white stripes, dark backpack, white sneakers, performing: deep wind-up, heavy roundhouse kick or uppercut smash with dramatic impact arc and recovery. All frames uniformly facing right, bold uniform pure-black (#000000) outer silhouette outline (2% of character height), crisp hard edges, zero anti-aliasing halo, solid flat uniform bright neon chroma-key green screen (#00FF00) background, no shadows, no gradients, no grid lines, no text.
```

#### 8. 海星女孩・防禦格擋 — `player:hero_starfish_guard`
- **用途**：雙臂交叉舉起防禦格擋硬直姿態 4 格
- **規格**：比例 `16:9` ｜ 4×1 連幀 · 8 FPS ｜ 綠幕去背 (`#00FF00`)
```text
16-bit HD pixel art retro SNES/GBA arcade beat-em-up art, crisp square pixels, rich warm palette, no blur, no anti-aliasing. 2D character/effect animation sprite sheet in lossless PNG quality, 4 sequential frames in an exact equal-sized 4x1 grid (left-to-right, top-to-bottom), consistent character scale, feature anchoring, and aligned foot baseline across every frame, at least 15% safety padding per cell, zero cross-cell clipping. Subject & action: cheerful Taiwanese elementary school girl beat-em-up heroine with long dark brown ponytail and light blue hair tie, emerald green and white track uniform with white stripes, dark backpack, white sneakers, performing: raised crossed-arms defensive block stance bracing against incoming hits. All frames uniformly facing right, bold uniform pure-black (#000000) outer silhouette outline (2% of character height), crisp hard edges, zero anti-aliasing halo, solid flat uniform bright neon chroma-key green screen (#00FF00) background, no shadows, no gradients, no grid lines, no text.
```

#### 9. 海星女孩・特殊技 (SP) — `player:hero_starfish_special`
- **用途**：消耗能量發動旋風斬／迴旋腳 10 格（金青色氣勁拖尾）
- **規格**：比例 `16:9` ｜ 5×2 連幀 · 14 FPS ｜ 綠幕去背 (`#00FF00`)
```text
16-bit HD pixel art retro SNES/GBA arcade beat-em-up art, crisp square pixels, rich warm palette, no blur, no anti-aliasing. 2D character/effect animation sprite sheet in lossless PNG quality, 10 sequential frames in an exact equal-sized 5x2 grid (left-to-right, top-to-bottom), consistent character scale, feature anchoring, and aligned foot baseline across every frame, at least 15% safety padding per cell, zero cross-cell clipping. Subject & action: cheerful Taiwanese elementary school girl beat-em-up heroine with long dark brown ponytail and light blue hair tie, emerald green and white track uniform with white stripes, dark backpack, white sneakers, performing: spinning hurricane slash or whirlwind kick special move surrounded by bright golden-cyan energy trails. All frames uniformly facing right, bold uniform pure-black (#000000) outer silhouette outline (2% of character height), crisp hard edges, zero anti-aliasing halo, solid flat uniform bright neon chroma-key green screen (#00FF00) background, no shadows, no gradients, no grid lines, no text.
```

#### 10. 海星女孩・必殺動作 (超必殺) — `player:hero_starfish_ultimate`
- **用途**：蹲身聚氣 → 金星光爆 → 全屏級終結打擊 10 格
- **規格**：比例 `16:9` ｜ 5×2 連幀 · 14 FPS ｜ 綠幕去背 (`#00FF00`)
```text
16-bit HD pixel art retro SNES/GBA arcade beat-em-up art, crisp square pixels, rich warm palette, no blur, no anti-aliasing. 2D character/effect animation sprite sheet in lossless PNG quality, 10 sequential frames in an exact equal-sized 5x2 grid (left-to-right, top-to-bottom), consistent character scale, feature anchoring, and aligned foot baseline across every frame, at least 15% safety padding per cell, zero cross-cell clipping. Subject & action: cheerful Taiwanese elementary school girl beat-em-up heroine with long dark brown ponytail and light blue hair tie, emerald green and white track uniform with white stripes, dark backpack, white sneakers, performing: dramatic charge-up crouch, blazing golden star aura burst, explosive full-power finisher strike. All frames uniformly facing right, bold uniform pure-black (#000000) outer silhouette outline (2% of character height), crisp hard edges, zero anti-aliasing halo, solid flat uniform bright neon chroma-key green screen (#00FF00) background, no shadows, no gradients, no grid lines, no text.
```

#### 11. 海星女孩・受傷硬直 — `player:hero_starfish_hurt`
- **用途**：遭到攻擊瞬間後仰與硬直僵直 4 格
- **規格**：比例 `16:9` ｜ 4×1 連幀 · 10 FPS ｜ 綠幕去背 (`#00FF00`)
```text
16-bit HD pixel art retro SNES/GBA arcade beat-em-up art, crisp square pixels, rich warm palette, no blur, no anti-aliasing. 2D character/effect animation sprite sheet in lossless PNG quality, 4 sequential frames in an exact equal-sized 4x1 grid (left-to-right, top-to-bottom), consistent character scale, feature anchoring, and aligned foot baseline across every frame, at least 15% safety padding per cell, zero cross-cell clipping. Subject & action: cheerful Taiwanese elementary school girl beat-em-up heroine with long dark brown ponytail and light blue hair tie, emerald green and white track uniform with white stripes, dark backpack, white sneakers, performing: sudden backward recoil, flinching hitstun pose, brief stagger. All frames uniformly facing right, bold uniform pure-black (#000000) outer silhouette outline (2% of character height), crisp hard edges, zero anti-aliasing halo, solid flat uniform bright neon chroma-key green screen (#00FF00) background, no shadows, no gradients, no grid lines, no text.
```

#### 12. 海星女孩・倒地／起身 — `player:hero_starfish_knockdown`
- **用途**：被打飛騰空 → 摔落彈地 → 撐地單膝起身 8 格
- **規格**：比例 `16:9` ｜ 4×2 連幀 · 10 FPS ｜ 綠幕去背 (`#00FF00`)
```text
16-bit HD pixel art retro SNES/GBA arcade beat-em-up art, crisp square pixels, rich warm palette, no blur, no anti-aliasing. 2D character/effect animation sprite sheet in lossless PNG quality, 8 sequential frames in an exact equal-sized 4x2 grid (left-to-right, top-to-bottom), consistent character scale, feature anchoring, and aligned foot baseline across every frame, at least 15% safety padding per cell, zero cross-cell clipping. Subject & action: cheerful Taiwanese elementary school girl beat-em-up heroine with long dark brown ponytail and light blue hair tie, emerald green and white track uniform with white stripes, dark backpack, white sneakers, performing: knocked backward through air, hitting floor flat with bounce, pushing up onto one knee to recover. All frames uniformly facing right, bold uniform pure-black (#000000) outer silhouette outline (2% of character height), crisp hard edges, zero anti-aliasing halo, solid flat uniform bright neon chroma-key green screen (#00FF00) background, no shadows, no gradients, no grid lines, no text.
```

#### 13. 海星女孩・勝利慶祝 — `player:hero_starfish_victory`
- **用途**：過關後振臂高呼的開心勝利慶祝動作 8 格
- **規格**：比例 `16:9` ｜ 4×2 連幀 · 10 FPS ｜ 綠幕去背 (`#00FF00`)
```text
16-bit HD pixel art retro SNES/GBA arcade beat-em-up art, crisp square pixels, rich warm palette, no blur, no anti-aliasing. 2D character/effect animation sprite sheet in lossless PNG quality, 8 sequential frames in an exact equal-sized 4x2 grid (left-to-right, top-to-bottom), consistent character scale, feature anchoring, and aligned foot baseline across every frame, at least 15% safety padding per cell, zero cross-cell clipping. Subject & action: cheerful Taiwanese elementary school girl beat-em-up heroine with long dark brown ponytail and light blue hair tie, emerald green and white track uniform with white stripes, dark backpack, white sneakers, performing: triumphant arcade stage-clear fist pump and cheerful victory pose. All frames uniformly facing right, bold uniform pure-black (#000000) outer silhouette outline (2% of character height), crisp hard edges, zero anti-aliasing halo, solid flat uniform bright neon chroma-key green screen (#00FF00) background, no shadows, no gradients, no grid lines, no text.
```

---

## 👾 敵人（共 13 項）

> 下列提示詞以預設主體 **暴走紅蟹兵**（`crab_punk`）示範；若要生成其他角色／敵人，請直接將英文描述與 Key 前綴替換為上方表格對應項目。

| # | 名稱 | Key | 比例 | 連幀 / FPS | 背景需求 | 中文用途說明 |
| :---: | :--- | :--- | :---: | :---: | :---: | :--- |
| 1 | 暴走紅蟹兵・單張立繪 | `enemy:crab_punk` | `1:1` | 單圖 (1×1) | 綠幕去背 `#00FF00` | 敵人標準戰鬥立繪（輪廓鮮明、朝左站立） |
| 2 | 暴走紅蟹兵・登場現身 (入場) | `enemy:crab_punk_spawn` | `16:9` | 4×2 (10 FPS) | 綠幕去背 `#00FF00` | 從高空躍下或跨步入場、著地蹲伏進入戒備 8 格 |
| 3 | 暴走紅蟹兵・待機 (站) | `enemy:crab_punk_idle` | `16:9` | 4×2 (8 FPS) | 綠幕去背 `#00FF00` | 敵人原地警戒呼吸循環 8 格 |
| 4 | 暴走紅蟹兵・巡邏走路 (走) | `enemy:crab_punk_walk` | `16:9` | 4×2 (10 FPS) | 綠幕去背 `#00FF00` | 逼近玩家的橫向行進走路循環 8 格 |
| 5 | 暴走紅蟹兵・衝刺追擊 (跑) | `enemy:crab_punk_run` | `16:9` | 5×2 (12 FPS) | 綠幕去背 `#00FF00` | 前傾疾跑追擊玩家 10 格（腳邊揚塵） |
| 6 | 暴走紅蟹兵・輕攻擊 (近戰) | `enemy:crab_punk_attack_light` | `16:9` | 4×2 (12 FPS) | 綠幕去背 `#00FF00` | 有明顯前搖提示的快速近戰揮拳／鉗擊 8 格 |
| 7 | 暴走紅蟹兵・重攻擊 (蓄力/突進) | `enemy:crab_punk_attack_heavy` | `16:9` | 4×2 (12 FPS) | 綠幕去背 `#00FF00` | 蓄力重砸或猛烈肩撞突進攻擊 8 格 |
| 8 | 暴走紅蟹兵・遠程攻擊 (發射) | `enemy:crab_punk_attack_ranged` | `16:9` | 4×2 (10 FPS) | 綠幕去背 `#00FF00` | 後仰蓄力向前發射墨汁／飛行道具 8 格 |
| 9 | 暴走紅蟹兵・防禦格擋 | `enemy:crab_punk_guard` | `16:9` | 4×1 (8 FPS) | 綠幕去背 `#00FF00` | 舉起雙手／蟹鉗／盾牌抵擋玩家攻擊 4 格 |
| 10 | 暴走紅蟹兵・特殊技 (敵人技能) | `enemy:crab_punk_special` | `16:9` | 5×2 (12 FPS) | 綠幕去背 `#00FF00` | 菁英敵人專屬迴旋撞擊／震吼／亂打連招 10 格 |
| 11 | 暴走紅蟹兵・受傷硬直 | `enemy:crab_punk_hurt` | `16:9` | 4×1 (10 FPS) | 綠幕去背 `#00FF00` | 受擊向後仰縮的打擊回饋硬直 4 格 |
| 12 | 暴走紅蟹兵・擊飛倒地／起身 | `enemy:crab_punk_knockdown` | `16:9` | 4×2 (10 FPS) | 綠幕去背 `#00FF00` | 擊飛滯空 → 落地彈跳 → 爬起身再戰 8 格 |
| 13 | 暴走紅蟹兵・擊破敗退 (KO) | `enemy:crab_punk_ko` | `16:9` | 4×2 (10 FPS) | 綠幕去背 `#00FF00` | HP 歸零時仰倒地面閃爍消失退場 8 格 |

### 完整提示詞明細

#### 1. 暴走紅蟹兵・單張立繪 — `enemy:crab_punk`
- **用途**：敵人標準戰鬥立繪（輪廓鮮明、朝左站立）
- **規格**：比例 `1:1` ｜ 單張靜圖 ｜ 綠幕去背 (`#00FF00`)
```text
16-bit HD pixel art retro SNES/GBA arcade beat-em-up art, crisp square pixels, rich warm palette, no blur, no anti-aliasing. Single centered game sprite: angry red cartoon street-punk crab monster with boxing claws and bandana, performing: menacing arcade enemy combat stance, clear silhouette, facing left, bold uniform pure-black (#000000) outer silhouette outline (2% of character height), crisp hard edges, zero anti-aliasing halo, solid flat uniform bright neon chroma-key green screen (#00FF00) background, no shadows, no gradients, no grid lines, no text.
```

#### 2. 暴走紅蟹兵・登場現身 (入場) — `enemy:crab_punk_spawn`
- **用途**：從高空躍下或跨步入場、著地蹲伏進入戒備 8 格
- **規格**：比例 `16:9` ｜ 4×2 連幀 · 10 FPS ｜ 綠幕去背 (`#00FF00`)
```text
16-bit HD pixel art retro SNES/GBA arcade beat-em-up art, crisp square pixels, rich warm palette, no blur, no anti-aliasing. 2D character/effect animation sprite sheet in lossless PNG quality, 8 sequential frames in an exact equal-sized 4x2 grid (left-to-right, top-to-bottom), consistent character scale, feature anchoring, and aligned foot baseline across every frame, at least 15% safety padding per cell, zero cross-cell clipping. Subject & action: angry red cartoon street-punk crab monster with boxing claws and bandana, performing: jumping down from above or stepping out aggressively, landing in a crouch and rising into combat stance. All frames uniformly facing left, bold uniform pure-black (#000000) outer silhouette outline (2% of character height), crisp hard edges, zero anti-aliasing halo, solid flat uniform bright neon chroma-key green screen (#00FF00) background, no shadows, no gradients, no grid lines, no text.
```

#### 3. 暴走紅蟹兵・待機 (站) — `enemy:crab_punk_idle`
- **用途**：敵人原地警戒呼吸循環 8 格
- **規格**：比例 `16:9` ｜ 4×2 連幀 · 8 FPS ｜ 綠幕去背 (`#00FF00`)
```text
16-bit HD pixel art retro SNES/GBA arcade beat-em-up art, crisp square pixels, rich warm palette, no blur, no anti-aliasing. 2D character/effect animation sprite sheet in lossless PNG quality, 8 sequential frames in an exact equal-sized 4x2 grid (left-to-right, top-to-bottom), consistent character scale, feature anchoring, and aligned foot baseline across every frame, at least 15% safety padding per cell, zero cross-cell clipping. Subject & action: angry red cartoon street-punk crab monster with boxing claws and bandana, performing: alert enemy idle breathing loop, bobbing menacingly in place. All frames uniformly facing left, bold uniform pure-black (#000000) outer silhouette outline (2% of character height), crisp hard edges, zero anti-aliasing halo, solid flat uniform bright neon chroma-key green screen (#00FF00) background, no shadows, no gradients, no grid lines, no text.
```

#### 4. 暴走紅蟹兵・巡邏走路 (走) — `enemy:crab_punk_walk`
- **用途**：逼近玩家的橫向行進走路循環 8 格
- **規格**：比例 `16:9` ｜ 4×2 連幀 · 10 FPS ｜ 綠幕去背 (`#00FF00`)
```text
16-bit HD pixel art retro SNES/GBA arcade beat-em-up art, crisp square pixels, rich warm palette, no blur, no anti-aliasing. 2D character/effect animation sprite sheet in lossless PNG quality, 8 sequential frames in an exact equal-sized 4x2 grid (left-to-right, top-to-bottom), consistent character scale, feature anchoring, and aligned foot baseline across every frame, at least 15% safety padding per cell, zero cross-cell clipping. Subject & action: angry red cartoon street-punk crab monster with boxing claws and bandana, performing: smooth side-scrolling enemy walk cycle marching toward the player. All frames uniformly facing left, bold uniform pure-black (#000000) outer silhouette outline (2% of character height), crisp hard edges, zero anti-aliasing halo, solid flat uniform bright neon chroma-key green screen (#00FF00) background, no shadows, no gradients, no grid lines, no text.
```

#### 5. 暴走紅蟹兵・衝刺追擊 (跑) — `enemy:crab_punk_run`
- **用途**：前傾疾跑追擊玩家 10 格（腳邊揚塵）
- **規格**：比例 `16:9` ｜ 5×2 連幀 · 12 FPS ｜ 綠幕去背 (`#00FF00`)
```text
16-bit HD pixel art retro SNES/GBA arcade beat-em-up art, crisp square pixels, rich warm palette, no blur, no anti-aliasing. 2D character/effect animation sprite sheet in lossless PNG quality, 10 sequential frames in an exact equal-sized 5x2 grid (left-to-right, top-to-bottom), consistent character scale, feature anchoring, and aligned foot baseline across every frame, at least 15% safety padding per cell, zero cross-cell clipping. Subject & action: angry red cartoon street-punk crab monster with boxing claws and bandana, performing: aggressive forward sprint/dash chasing the player with fierce leaning posture and dust puffs. All frames uniformly facing left, bold uniform pure-black (#000000) outer silhouette outline (2% of character height), crisp hard edges, zero anti-aliasing halo, solid flat uniform bright neon chroma-key green screen (#00FF00) background, no shadows, no gradients, no grid lines, no text.
```

#### 6. 暴走紅蟹兵・輕攻擊 (近戰) — `enemy:crab_punk_attack_light`
- **用途**：有明顯前搖提示的快速近戰揮拳／鉗擊 8 格
- **規格**：比例 `16:9` ｜ 4×2 連幀 · 12 FPS ｜ 綠幕去背 (`#00FF00`)
```text
16-bit HD pixel art retro SNES/GBA arcade beat-em-up art, crisp square pixels, rich warm palette, no blur, no anti-aliasing. 2D character/effect animation sprite sheet in lossless PNG quality, 8 sequential frames in an exact equal-sized 4x2 grid (left-to-right, top-to-bottom), consistent character scale, feature anchoring, and aligned foot baseline across every frame, at least 15% safety padding per cell, zero cross-cell clipping. Subject & action: angry red cartoon street-punk crab monster with boxing claws and bandana, performing: quick melee punch or claw strike with clear telegraph wind-up and crisp motion smear. All frames uniformly facing left, bold uniform pure-black (#000000) outer silhouette outline (2% of character height), crisp hard edges, zero anti-aliasing halo, solid flat uniform bright neon chroma-key green screen (#00FF00) background, no shadows, no gradients, no grid lines, no text.
```

#### 7. 暴走紅蟹兵・重攻擊 (蓄力/突進) — `enemy:crab_punk_attack_heavy`
- **用途**：蓄力重砸或猛烈肩撞突進攻擊 8 格
- **規格**：比例 `16:9` ｜ 4×2 連幀 · 12 FPS ｜ 綠幕去背 (`#00FF00`)
```text
16-bit HD pixel art retro SNES/GBA arcade beat-em-up art, crisp square pixels, rich warm palette, no blur, no anti-aliasing. 2D character/effect animation sprite sheet in lossless PNG quality, 8 sequential frames in an exact equal-sized 4x2 grid (left-to-right, top-to-bottom), consistent character scale, feature anchoring, and aligned foot baseline across every frame, at least 15% safety padding per cell, zero cross-cell clipping. Subject & action: angry red cartoon street-punk crab monster with boxing claws and bandana, performing: heavy wind-up slam or lunging shoulder tackle with dramatic impact arc and recovery. All frames uniformly facing left, bold uniform pure-black (#000000) outer silhouette outline (2% of character height), crisp hard edges, zero anti-aliasing halo, solid flat uniform bright neon chroma-key green screen (#00FF00) background, no shadows, no gradients, no grid lines, no text.
```

#### 8. 暴走紅蟹兵・遠程攻擊 (發射) — `enemy:crab_punk_attack_ranged`
- **用途**：後仰蓄力向前發射墨汁／飛行道具 8 格
- **規格**：比例 `16:9` ｜ 4×2 連幀 · 10 FPS ｜ 綠幕去背 (`#00FF00`)
```text
16-bit HD pixel art retro SNES/GBA arcade beat-em-up art, crisp square pixels, rich warm palette, no blur, no anti-aliasing. 2D character/effect animation sprite sheet in lossless PNG quality, 8 sequential frames in an exact equal-sized 4x2 grid (left-to-right, top-to-bottom), consistent character scale, feature anchoring, and aligned foot baseline across every frame, at least 15% safety padding per cell, zero cross-cell clipping. Subject & action: angry red cartoon street-punk crab monster with boxing claws and bandana, performing: rearing back to gather charge and firing a projectile, ink ball, or energy shot forward. All frames uniformly facing left, bold uniform pure-black (#000000) outer silhouette outline (2% of character height), crisp hard edges, zero anti-aliasing halo, solid flat uniform bright neon chroma-key green screen (#00FF00) background, no shadows, no gradients, no grid lines, no text.
```

#### 9. 暴走紅蟹兵・防禦格擋 — `enemy:crab_punk_guard`
- **用途**：舉起雙手／蟹鉗／盾牌抵擋玩家攻擊 4 格
- **規格**：比例 `16:9` ｜ 4×1 連幀 · 8 FPS ｜ 綠幕去背 (`#00FF00`)
```text
16-bit HD pixel art retro SNES/GBA arcade beat-em-up art, crisp square pixels, rich warm palette, no blur, no anti-aliasing. 2D character/effect animation sprite sheet in lossless PNG quality, 4 sequential frames in an exact equal-sized 4x1 grid (left-to-right, top-to-bottom), consistent character scale, feature anchoring, and aligned foot baseline across every frame, at least 15% safety padding per cell, zero cross-cell clipping. Subject & action: angry red cartoon street-punk crab monster with boxing claws and bandana, performing: raising arms, claws, or shield defensively to block incoming attacks while bracing back. All frames uniformly facing left, bold uniform pure-black (#000000) outer silhouette outline (2% of character height), crisp hard edges, zero anti-aliasing halo, solid flat uniform bright neon chroma-key green screen (#00FF00) background, no shadows, no gradients, no grid lines, no text.
```

#### 10. 暴走紅蟹兵・特殊技 (敵人技能) — `enemy:crab_punk_special`
- **用途**：菁英敵人專屬迴旋撞擊／震吼／亂打連招 10 格
- **規格**：比例 `16:9` ｜ 5×2 連幀 · 12 FPS ｜ 綠幕去背 (`#00FF00`)
```text
16-bit HD pixel art retro SNES/GBA arcade beat-em-up art, crisp square pixels, rich warm palette, no blur, no anti-aliasing. 2D character/effect animation sprite sheet in lossless PNG quality, 10 sequential frames in an exact equal-sized 5x2 grid (left-to-right, top-to-bottom), consistent character scale, feature anchoring, and aligned foot baseline across every frame, at least 15% safety padding per cell, zero cross-cell clipping. Subject & action: angry red cartoon street-punk crab monster with boxing claws and bandana, performing: elite enemy signature move: spinning tackle, shockwave roar, or frenzy flurry with bright energy sparks. All frames uniformly facing left, bold uniform pure-black (#000000) outer silhouette outline (2% of character height), crisp hard edges, zero anti-aliasing halo, solid flat uniform bright neon chroma-key green screen (#00FF00) background, no shadows, no gradients, no grid lines, no text.
```

#### 11. 暴走紅蟹兵・受傷硬直 — `enemy:crab_punk_hurt`
- **用途**：受擊向後仰縮的打擊回饋硬直 4 格
- **規格**：比例 `16:9` ｜ 4×1 連幀 · 10 FPS ｜ 綠幕去背 (`#00FF00`)
```text
16-bit HD pixel art retro SNES/GBA arcade beat-em-up art, crisp square pixels, rich warm palette, no blur, no anti-aliasing. 2D character/effect animation sprite sheet in lossless PNG quality, 4 sequential frames in an exact equal-sized 4x1 grid (left-to-right, top-to-bottom), consistent character scale, feature anchoring, and aligned foot baseline across every frame, at least 15% safety padding per cell, zero cross-cell clipping. Subject & action: angry red cartoon street-punk crab monster with boxing claws and bandana, performing: flinching backward hitstun recoil upon taking a punch. All frames uniformly facing left, bold uniform pure-black (#000000) outer silhouette outline (2% of character height), crisp hard edges, zero anti-aliasing halo, solid flat uniform bright neon chroma-key green screen (#00FF00) background, no shadows, no gradients, no grid lines, no text.
```

#### 12. 暴走紅蟹兵・擊飛倒地／起身 — `enemy:crab_punk_knockdown`
- **用途**：擊飛滯空 → 落地彈跳 → 爬起身再戰 8 格
- **規格**：比例 `16:9` ｜ 4×2 連幀 · 10 FPS ｜ 綠幕去背 (`#00FF00`)
```text
16-bit HD pixel art retro SNES/GBA arcade beat-em-up art, crisp square pixels, rich warm palette, no blur, no anti-aliasing. 2D character/effect animation sprite sheet in lossless PNG quality, 8 sequential frames in an exact equal-sized 4x2 grid (left-to-right, top-to-bottom), consistent character scale, feature anchoring, and aligned foot baseline across every frame, at least 15% safety padding per cell, zero cross-cell clipping. Subject & action: angry red cartoon street-punk crab monster with boxing claws and bandana, performing: launched airborne backward, hitting floor flat with bounce, pushing up onto knees to recover. All frames uniformly facing left, bold uniform pure-black (#000000) outer silhouette outline (2% of character height), crisp hard edges, zero anti-aliasing halo, solid flat uniform bright neon chroma-key green screen (#00FF00) background, no shadows, no gradients, no grid lines, no text.
```

#### 13. 暴走紅蟹兵・擊破敗退 (KO) — `enemy:crab_punk_ko`
- **用途**：HP 歸零時仰倒地面閃爍消失退場 8 格
- **規格**：比例 `16:9` ｜ 4×2 連幀 · 10 FPS ｜ 綠幕去背 (`#00FF00`)
```text
16-bit HD pixel art retro SNES/GBA arcade beat-em-up art, crisp square pixels, rich warm palette, no blur, no anti-aliasing. 2D character/effect animation sprite sheet in lossless PNG quality, 8 sequential frames in an exact equal-sized 4x2 grid (left-to-right, top-to-bottom), consistent character scale, feature anchoring, and aligned foot baseline across every frame, at least 15% safety padding per cell, zero cross-cell clipping. Subject & action: angry red cartoon street-punk crab monster with boxing claws and bandana, performing: dramatic defeat collapse slammed flat on the ground, blinking and fading out in KO sprawl. All frames uniformly facing left, bold uniform pure-black (#000000) outer silhouette outline (2% of character height), crisp hard edges, zero anti-aliasing halo, solid flat uniform bright neon chroma-key green screen (#00FF00) background, no shadows, no gradients, no grid lines, no text.
```

---

## 👑 關卡頭目（共 10 項）

> 下列提示詞以預設主體 **深淵病毒魔王**（`boss_virus`）示範；若要生成其他角色／敵人，請直接將英文描述與 Key 前綴替換為上方表格對應項目。

| # | 名稱 | Key | 比例 | 連幀 / FPS | 背景需求 | 中文用途說明 |
| :---: | :--- | :--- | :---: | :---: | :---: | :--- |
| 1 | 深淵病毒魔王・頭目立繪 | `boss:boss_virus` | `4:3` | 單圖 (1×1) | 綠幕去背 `#00FF00` | 巨大魄力頭目單張立繪，用於登場海報與警告畫面 |
| 2 | 深淵病毒魔王・霸氣登場 | `boss:boss_virus_intro` | `16:9` | 4×2 (10 FPS) | 綠幕去背 `#00FF00` | 震撼降落砸裂地面並怒吼示威的登場動畫 8 格 |
| 3 | 深淵病毒魔王・待機威嚇 (站) | `boss:boss_virus_idle` | `16:9` | 4×2 (8 FPS) | 綠幕去背 `#00FF00` | 巨體頭目伴隨脈衝光芒威嚇呼吸循環 8 格 |
| 4 | 深淵病毒魔王・壓迫移動 (走) | `boss:boss_virus_walk` | `16:9` | 4×2 (10 FPS) | 綠幕去背 `#00FF00` | 沉重震地步步逼近玩家的壓迫行走 8 格 |
| 5 | 深淵病毒魔王・衝鋒突進 (跑) | `boss:boss_virus_charge` | `16:9` | 5×2 (12 FPS) | 綠幕去背 `#00FF00` | 霸體裝甲衝鋒突進伴隨氣浪塵暴 10 格 |
| 6 | 深淵病毒魔王・重擊揮砍 (普攻) | `boss:boss_virus_attack` | `16:9` | 4×2 (10 FPS) | 綠幕去背 `#00FF00` | 大範圍揮爪／武器重砸震波攻擊 8 格 |
| 7 | 深淵病毒魔王・遠程彈幕 | `boss:boss_virus_ranged` | `16:9` | 4×2 (10 FPS) | 綠幕去背 `#00FF00` | 向前散射大量毒球或烈焰彈幕 8 格 |
| 8 | 深淵病毒魔王・全屏必殺大招 | `boss:boss_virus_super` | `16:9` | 5×2 (12 FPS) | 綠幕去背 `#00FF00` | 怒吼聚能釋放全場毀滅性毒霧／能量轟炸 10 格 |
| 9 | 深淵病毒魔王・破防硬直 (受擊) | `boss:boss_virus_hurt` | `16:9` | 4×1 (10 FPS) | 綠幕去背 `#00FF00` | 護甲擊破後掩胸後退的破防硬直 4 格 |
| 10 | 深淵病毒魔王・擊破爆炸 (倒地 KO) | `boss:boss_virus_defeat` | `16:9` | 4×2 (10 FPS) | 綠幕去背 `#00FF00` | 連續火花爆炸中轟然倒下的擊破動畫 8 格 |

### 完整提示詞明細

#### 1. 深淵病毒魔王・頭目立繪 — `boss:boss_virus`
- **用途**：巨大魄力頭目單張立繪，用於登場海報與警告畫面
- **規格**：比例 `4:3` ｜ 單張靜圖 ｜ 綠幕去背 (`#00FF00`)
```text
16-bit HD pixel art retro SNES/GBA arcade beat-em-up art, crisp square pixels, rich warm palette, no blur, no anti-aliasing. Single centered game sprite: colossal toxic green and dark purple virus overlord monster with glowing red eyes, sharp fangs, dripping slime, swirling dark tendrils, performing: imposing giant arcade final boss pose radiating overwhelming power, facing left, bold uniform pure-black (#000000) outer silhouette outline (2% of character height), crisp hard edges, zero anti-aliasing halo, solid flat uniform bright neon chroma-key green screen (#00FF00) background, no shadows, no gradients, no grid lines, no text.
```

#### 2. 深淵病毒魔王・霸氣登場 — `boss:boss_virus_intro`
- **用途**：震撼降落砸裂地面並怒吼示威的登場動畫 8 格
- **規格**：比例 `16:9` ｜ 4×2 連幀 · 10 FPS ｜ 綠幕去背 (`#00FF00`)
```text
16-bit HD pixel art retro SNES/GBA arcade beat-em-up art, crisp square pixels, rich warm palette, no blur, no anti-aliasing. 2D character/effect animation sprite sheet in lossless PNG quality, 8 sequential frames in an exact equal-sized 4x2 grid (left-to-right, top-to-bottom), consistent character scale, feature anchoring, and aligned foot baseline across every frame, at least 15% safety padding per cell, zero cross-cell clipping. Subject & action: colossal toxic green and dark purple virus overlord monster with glowing red eyes, sharp fangs, dripping slime, swirling dark tendrils, performing: dramatic arena entrance drop, ground-cracking slam, and intimidating boss roar. All frames uniformly facing left, bold uniform pure-black (#000000) outer silhouette outline (2% of character height), crisp hard edges, zero anti-aliasing halo, solid flat uniform bright neon chroma-key green screen (#00FF00) background, no shadows, no gradients, no grid lines, no text.
```

#### 3. 深淵病毒魔王・待機威嚇 (站) — `boss:boss_virus_idle`
- **用途**：巨體頭目伴隨脈衝光芒威嚇呼吸循環 8 格
- **規格**：比例 `16:9` ｜ 4×2 連幀 · 8 FPS ｜ 綠幕去背 (`#00FF00`)
```text
16-bit HD pixel art retro SNES/GBA arcade beat-em-up art, crisp square pixels, rich warm palette, no blur, no anti-aliasing. 2D character/effect animation sprite sheet in lossless PNG quality, 8 sequential frames in an exact equal-sized 4x2 grid (left-to-right, top-to-bottom), consistent character scale, feature anchoring, and aligned foot baseline across every frame, at least 15% safety padding per cell, zero cross-cell clipping. Subject & action: colossal toxic green and dark purple virus overlord monster with glowing red eyes, sharp fangs, dripping slime, swirling dark tendrils, performing: towering intimidating boss breathing loop with pulsing energy glow. All frames uniformly facing left, bold uniform pure-black (#000000) outer silhouette outline (2% of character height), crisp hard edges, zero anti-aliasing halo, solid flat uniform bright neon chroma-key green screen (#00FF00) background, no shadows, no gradients, no grid lines, no text.
```

#### 4. 深淵病毒魔王・壓迫移動 (走) — `boss:boss_virus_walk`
- **用途**：沉重震地步步逼近玩家的壓迫行走 8 格
- **規格**：比例 `16:9` ｜ 4×2 連幀 · 10 FPS ｜ 綠幕去背 (`#00FF00`)
```text
16-bit HD pixel art retro SNES/GBA arcade beat-em-up art, crisp square pixels, rich warm palette, no blur, no anti-aliasing. 2D character/effect animation sprite sheet in lossless PNG quality, 8 sequential frames in an exact equal-sized 4x2 grid (left-to-right, top-to-bottom), consistent character scale, feature anchoring, and aligned foot baseline across every frame, at least 15% safety padding per cell, zero cross-cell clipping. Subject & action: colossal toxic green and dark purple virus overlord monster with glowing red eyes, sharp fangs, dripping slime, swirling dark tendrils, performing: heavy ground-shaking menacing stride advancing steadily toward the player. All frames uniformly facing left, bold uniform pure-black (#000000) outer silhouette outline (2% of character height), crisp hard edges, zero anti-aliasing halo, solid flat uniform bright neon chroma-key green screen (#00FF00) background, no shadows, no gradients, no grid lines, no text.
```

#### 5. 深淵病毒魔王・衝鋒突進 (跑) — `boss:boss_virus_charge`
- **用途**：霸體裝甲衝鋒突進伴隨氣浪塵暴 10 格
- **規格**：比例 `16:9` ｜ 5×2 連幀 · 12 FPS ｜ 綠幕去背 (`#00FF00`)
```text
16-bit HD pixel art retro SNES/GBA arcade beat-em-up art, crisp square pixels, rich warm palette, no blur, no anti-aliasing. 2D character/effect animation sprite sheet in lossless PNG quality, 10 sequential frames in an exact equal-sized 5x2 grid (left-to-right, top-to-bottom), consistent character scale, feature anchoring, and aligned foot baseline across every frame, at least 15% safety padding per cell, zero cross-cell clipping. Subject & action: colossal toxic green and dark purple virus overlord monster with glowing red eyes, sharp fangs, dripping slime, swirling dark tendrils, performing: unstoppable armored boss dash rush forward with surging aura and ground dust bursts. All frames uniformly facing left, bold uniform pure-black (#000000) outer silhouette outline (2% of character height), crisp hard edges, zero anti-aliasing halo, solid flat uniform bright neon chroma-key green screen (#00FF00) background, no shadows, no gradients, no grid lines, no text.
```

#### 6. 深淵病毒魔王・重擊揮砍 (普攻) — `boss:boss_virus_attack`
- **用途**：大範圍揮爪／武器重砸震波攻擊 8 格
- **規格**：比例 `16:9` ｜ 4×2 連幀 · 10 FPS ｜ 綠幕去背 (`#00FF00`)
```text
16-bit HD pixel art retro SNES/GBA arcade beat-em-up art, crisp square pixels, rich warm palette, no blur, no anti-aliasing. 2D character/effect animation sprite sheet in lossless PNG quality, 8 sequential frames in an exact equal-sized 4x2 grid (left-to-right, top-to-bottom), consistent character scale, feature anchoring, and aligned foot baseline across every frame, at least 15% safety padding per cell, zero cross-cell clipping. Subject & action: colossal toxic green and dark purple virus overlord monster with glowing red eyes, sharp fangs, dripping slime, swirling dark tendrils, performing: dramatic telegraph wind-up, sweeping heavy claw or slam shockwave attack. All frames uniformly facing left, bold uniform pure-black (#000000) outer silhouette outline (2% of character height), crisp hard edges, zero anti-aliasing halo, solid flat uniform bright neon chroma-key green screen (#00FF00) background, no shadows, no gradients, no grid lines, no text.
```

#### 7. 深淵病毒魔王・遠程彈幕 — `boss:boss_virus_ranged`
- **用途**：向前散射大量毒球或烈焰彈幕 8 格
- **規格**：比例 `16:9` ｜ 4×2 連幀 · 10 FPS ｜ 綠幕去背 (`#00FF00`)
```text
16-bit HD pixel art retro SNES/GBA arcade beat-em-up art, crisp square pixels, rich warm palette, no blur, no anti-aliasing. 2D character/effect animation sprite sheet in lossless PNG quality, 8 sequential frames in an exact equal-sized 4x2 grid (left-to-right, top-to-bottom), consistent character scale, feature anchoring, and aligned foot baseline across every frame, at least 15% safety padding per cell, zero cross-cell clipping. Subject & action: colossal toxic green and dark purple virus overlord monster with glowing red eyes, sharp fangs, dripping slime, swirling dark tendrils, performing: unleashing a spread volley of glowing toxic orbs or fiery energy projectiles across the arena. All frames uniformly facing left, bold uniform pure-black (#000000) outer silhouette outline (2% of character height), crisp hard edges, zero anti-aliasing halo, solid flat uniform bright neon chroma-key green screen (#00FF00) background, no shadows, no gradients, no grid lines, no text.
```

#### 8. 深淵病毒魔王・全屏必殺大招 — `boss:boss_virus_super`
- **用途**：怒吼聚能釋放全場毀滅性毒霧／能量轟炸 10 格
- **規格**：比例 `16:9` ｜ 5×2 連幀 · 12 FPS ｜ 綠幕去背 (`#00FF00`)
```text
16-bit HD pixel art retro SNES/GBA arcade beat-em-up art, crisp square pixels, rich warm palette, no blur, no anti-aliasing. 2D character/effect animation sprite sheet in lossless PNG quality, 10 sequential frames in an exact equal-sized 5x2 grid (left-to-right, top-to-bottom), consistent character scale, feature anchoring, and aligned foot baseline across every frame, at least 15% safety padding per cell, zero cross-cell clipping. Subject & action: colossal toxic green and dark purple virus overlord monster with glowing red eyes, sharp fangs, dripping slime, swirling dark tendrils, performing: boss roaring charge-up releasing a massive toxic or fiery super energy barrage. All frames uniformly facing left, bold uniform pure-black (#000000) outer silhouette outline (2% of character height), crisp hard edges, zero anti-aliasing halo, solid flat uniform bright neon chroma-key green screen (#00FF00) background, no shadows, no gradients, no grid lines, no text.
```

#### 9. 深淵病毒魔王・破防硬直 (受擊) — `boss:boss_virus_hurt`
- **用途**：護甲擊破後掩胸後退的破防硬直 4 格
- **規格**：比例 `16:9` ｜ 4×1 連幀 · 10 FPS ｜ 綠幕去背 (`#00FF00`)
```text
16-bit HD pixel art retro SNES/GBA arcade beat-em-up art, crisp square pixels, rich warm palette, no blur, no anti-aliasing. 2D character/effect animation sprite sheet in lossless PNG quality, 4 sequential frames in an exact equal-sized 4x1 grid (left-to-right, top-to-bottom), consistent character scale, feature anchoring, and aligned foot baseline across every frame, at least 15% safety padding per cell, zero cross-cell clipping. Subject & action: colossal toxic green and dark purple virus overlord monster with glowing red eyes, sharp fangs, dripping slime, swirling dark tendrils, performing: staggered armor-break recoil pose clutching chest in shock. All frames uniformly facing left, bold uniform pure-black (#000000) outer silhouette outline (2% of character height), crisp hard edges, zero anti-aliasing halo, solid flat uniform bright neon chroma-key green screen (#00FF00) background, no shadows, no gradients, no grid lines, no text.
```

#### 10. 深淵病毒魔王・擊破爆炸 (倒地 KO) — `boss:boss_virus_defeat`
- **用途**：連續火花爆炸中轟然倒下的擊破動畫 8 格
- **規格**：比例 `16:9` ｜ 4×2 連幀 · 10 FPS ｜ 綠幕去背 (`#00FF00`)
```text
16-bit HD pixel art retro SNES/GBA arcade beat-em-up art, crisp square pixels, rich warm palette, no blur, no anti-aliasing. 2D character/effect animation sprite sheet in lossless PNG quality, 8 sequential frames in an exact equal-sized 4x2 grid (left-to-right, top-to-bottom), consistent character scale, feature anchoring, and aligned foot baseline across every frame, at least 15% safety padding per cell, zero cross-cell clipping. Subject & action: colossal toxic green and dark purple virus overlord monster with glowing red eyes, sharp fangs, dripping slime, swirling dark tendrils, performing: dramatic boss defeat sequence collapsing amid sparks and bright explosion bursts. All frames uniformly facing left, bold uniform pure-black (#000000) outer silhouette outline (2% of character height), crisp hard edges, zero anti-aliasing halo, solid flat uniform bright neon chroma-key green screen (#00FF00) background, no shadows, no gradients, no grid lines, no text.
```

---

## 🏛️ 建築物（共 14 項）

| # | 名稱 | Key | 比例 | 連幀 / FPS | 背景需求 | 中文用途說明 |
| :---: | :--- | :--- | :---: | :---: | :---: | :--- |
| 1 | 🏫 海星國小校門牌樓 | `prop:bldg_school_gate` | `16:9` | 單圖 (1×1) | 綠幕去背 `#00FF00` | 獨立去背紅磚石拱門校門，配敞開鐵門與海星徽章 |
| 2 | 🧱 紅磚教學大樓 | `prop:bldg_classroom` | `16:9` | 單圖 (1×1) | 綠幕去背 `#00FF00` | 兩層樓紅磚國小教室，含拱窗、白色陽台與綠瓦屋頂 |
| 3 | ⛩️ 台灣古廟／牌樓 | `prop:bldg_temple` | `4:3` | 單圖 (1×1) | 綠幕去背 `#00FF00` | 燕尾屋脊朱紅台灣廟宇牌樓，含龍柱與紅燈籠 |
| 4 | 🍜 復古早餐店／麵攤 | `prop:bldg_breakfast_shop` | `4:3` | 單圖 (1×1) | 綠幕去背 `#00FF00` | 條紋遮雨棚懷舊台灣早餐店，含暖光攤台與蒸汽鍋 |
| 5 | 🏪 街角便利商店 | `prop:bldg_convenience_store` | `16:9` | 單圖 (1×1) | 綠幕去背 `#00FF00` | 橘綠紅條紋看板的街角超商，含大片玻璃窗與自動門 |
| 6 | 🎮 復古街機電玩城 | `prop:bldg_arcade_hall` | `4:3` | 單圖 (1×1) | 綠幕去背 `#00FF00` | 90 年代洋紅／青色霓虹街機廳外觀（怒之鐵拳風） |
| 7 | 🏥 懷舊醫院／保健室 | `prop:bldg_hospital` | `16:9` | 單圖 (1×1) | 綠幕去背 `#00FF00` | 米白磁磚懷舊診所與紅十字雨棚入口建築 |
| 8 | 🚉 復古火車站／公車亭 | `prop:bldg_station` | `16:9` | 單圖 (1×1) | 綠幕去背 `#00FF00` | 木造山牆屋頂老火車站，附掛鐘與售票窗口 |
| 9 | 🏯 古風城門／武館 | `prop:bldg_dojo_fort` | `4:3` | 單圖 (1×1) | 綠幕去背 `#00FF00` | 吞食天地風飛簷瓦頂武館／城門，配垂掛錦旗 |
| 10 | 🗼 港口燈塔／瞭望塔 | `prop:bldg_lighthouse` | `1:1` | 單圖 (1×1) | 綠幕去背 `#00FF00` | 紅白條紋海港燈塔，含金色探照燈室與鐵欄杆 |
| 11 | 🏢 霓虹商店街騎樓 | `prop:bldg_shophouse` | `16:9` | 單圖 (1×1) | 綠幕去背 `#00FF00` | 台灣二層樓騎樓街屋立面，含柱列與抽象霓虹招牌 |
| 12 | 🏭 廢棄工廠／魔王基地 | `prop:bldg_factory_base` | `16:9` | 單圖 (1×1) | 綠幕去背 `#00FF00` | 生鏽鐵皮反派基地倉庫，含雙煙囪與螢光毒綠排風口 |
| 13 | 🌳 校園涼亭／司令台 | `prop:bldg_pavilion` | `4:3` | 單圖 (1×1) | 綠幕去背 `#00FF00` | 校園角落斜頂涼亭與升旗司令台（附石椅與盆栽） |
| 14 | 🏰 奇幻城堡／終極要塞 | `prop:bldg_castle_fortress` | `4:3` | 單圖 (1×1) | 綠幕去背 `#00FF00` | 最終頭目關卡用的暗石堡壘與紫色尖塔鐵閘門 |

### 完整提示詞明細

#### 1. 🏫 海星國小校門牌樓 — `prop:bldg_school_gate`
- **用途**：獨立去背紅磚石拱門校門，配敞開鐵門與海星徽章
- **規格**：比例 `16:9` ｜ 單張靜圖 ｜ 綠幕去背 (`#00FF00`)
```text
16-bit HD pixel art retro SNES/GBA arcade beat-em-up art, crisp square pixels, rich warm palette, no blur, no anti-aliasing. Side-scrolling 2.5D arcade standalone game building / landmark: Warm stone archway Taiwanese elementary school entrance gate with red brick pillars, ornate open dark wrought-iron gates, golden starfish crest emblem. Clean front-elevation slight three-quarter arcade perspective, rich pixel architectural detail, flat bottom ground base ready for stage placement, bold uniform pure-black (#000000) outer silhouette outline (2% of character height), crisp hard edges, zero anti-aliasing halo, solid flat uniform bright neon chroma-key green screen (#00FF00) background, no shadows, no gradients, no grid lines, no text, no characters, no readable text.
```

#### 2. 🧱 紅磚教學大樓 — `prop:bldg_classroom`
- **用途**：兩層樓紅磚國小教室，含拱窗、白色陽台與綠瓦屋頂
- **規格**：比例 `16:9` ｜ 單張靜圖 ｜ 綠幕去背 (`#00FF00`)
```text
16-bit HD pixel art retro SNES/GBA arcade beat-em-up art, crisp square pixels, rich warm palette, no blur, no anti-aliasing. Side-scrolling 2.5D arcade standalone game building / landmark: Classic two-story Taiwanese elementary school red-brick classroom building with arched windows, white trim balconies, green terracotta roof, clock tower accent. Clean front-elevation slight three-quarter arcade perspective, rich pixel architectural detail, flat bottom ground base ready for stage placement, bold uniform pure-black (#000000) outer silhouette outline (2% of character height), crisp hard edges, zero anti-aliasing halo, solid flat uniform bright neon chroma-key green screen (#00FF00) background, no shadows, no gradients, no grid lines, no text, no characters, no readable text.
```

#### 3. ⛩️ 台灣古廟／牌樓 — `prop:bldg_temple`
- **用途**：燕尾屋脊朱紅台灣廟宇牌樓，含龍柱與紅燈籠
- **規格**：比例 `4:3` ｜ 單張靜圖 ｜ 綠幕去背 (`#00FF00`)
```text
16-bit HD pixel art retro SNES/GBA arcade beat-em-up art, crisp square pixels, rich warm palette, no blur, no anti-aliasing. Side-scrolling 2.5D arcade standalone game building / landmark: Traditional ornate Taiwanese temple gatehouse with curved vermilion swallowtail roof ridges, dragon pillars, hanging red lanterns, gold decorative eaves. Clean front-elevation slight three-quarter arcade perspective, rich pixel architectural detail, flat bottom ground base ready for stage placement, bold uniform pure-black (#000000) outer silhouette outline (2% of character height), crisp hard edges, zero anti-aliasing halo, solid flat uniform bright neon chroma-key green screen (#00FF00) background, no shadows, no gradients, no grid lines, no text, no characters, no readable text.
```

#### 4. 🍜 復古早餐店／麵攤 — `prop:bldg_breakfast_shop`
- **用途**：條紋遮雨棚懷舊台灣早餐店，含暖光攤台與蒸汽鍋
- **規格**：比例 `4:3` ｜ 單張靜圖 ｜ 綠幕去背 (`#00FF00`)
```text
16-bit HD pixel art retro SNES/GBA arcade beat-em-up art, crisp square pixels, rich warm palette, no blur, no anti-aliasing. Side-scrolling 2.5D arcade standalone game building / landmark: Nostalgic Taiwanese retro breakfast diner and noodle stall storefront with striped fabric awning, warm glowing counter, steam pots, wooden stools. Clean front-elevation slight three-quarter arcade perspective, rich pixel architectural detail, flat bottom ground base ready for stage placement, bold uniform pure-black (#000000) outer silhouette outline (2% of character height), crisp hard edges, zero anti-aliasing halo, solid flat uniform bright neon chroma-key green screen (#00FF00) background, no shadows, no gradients, no grid lines, no text, no characters, no readable text.
```

#### 5. 🏪 街角便利商店 — `prop:bldg_convenience_store`
- **用途**：橘綠紅條紋看板的街角超商，含大片玻璃窗與自動門
- **規格**：比例 `16:9` ｜ 單張靜圖 ｜ 綠幕去背 (`#00FF00`)
```text
16-bit HD pixel art retro SNES/GBA arcade beat-em-up art, crisp square pixels, rich warm palette, no blur, no anti-aliasing. Side-scrolling 2.5D arcade standalone game building / landmark: Classic retro Taiwanese corner convenience store building with bright orange-green-red stripe fascia, wide illuminated glass front windows, automatic sliding doors. Clean front-elevation slight three-quarter arcade perspective, rich pixel architectural detail, flat bottom ground base ready for stage placement, bold uniform pure-black (#000000) outer silhouette outline (2% of character height), crisp hard edges, zero anti-aliasing halo, solid flat uniform bright neon chroma-key green screen (#00FF00) background, no shadows, no gradients, no grid lines, no text, no characters, no readable text.
```

#### 6. 🎮 復古街機電玩城 — `prop:bldg_arcade_hall`
- **用途**：90 年代洋紅／青色霓虹街機廳外觀（怒之鐵拳風）
- **規格**：比例 `4:3` ｜ 單張靜圖 ｜ 綠幕去背 (`#00FF00`)
```text
16-bit HD pixel art retro SNES/GBA arcade beat-em-up art, crisp square pixels, rich warm palette, no blur, no anti-aliasing. Side-scrolling 2.5D arcade standalone game building / landmark: 90s retro arcade game center storefront inspired by Streets of Rage, glowing magenta and cyan neon signs, awning entrance, glowing cabinet silhouettes inside. Clean front-elevation slight three-quarter arcade perspective, rich pixel architectural detail, flat bottom ground base ready for stage placement, bold uniform pure-black (#000000) outer silhouette outline (2% of character height), crisp hard edges, zero anti-aliasing halo, solid flat uniform bright neon chroma-key green screen (#00FF00) background, no shadows, no gradients, no grid lines, no text, no characters, no readable text.
```

#### 7. 🏥 懷舊醫院／保健室 — `prop:bldg_hospital`
- **用途**：米白磁磚懷舊診所與紅十字雨棚入口建築
- **規格**：比例 `16:9` ｜ 單張靜圖 ｜ 綠幕去背 (`#00FF00`)
```text
16-bit HD pixel art retro SNES/GBA arcade beat-em-up art, crisp square pixels, rich warm palette, no blur, no anti-aliasing. Side-scrolling 2.5D arcade standalone game building / landmark: Clean retro Taiwanese clinic and school infirmary building with tiled cream facade, red cross emblem above entrance canopy, turquoise framed windows. Clean front-elevation slight three-quarter arcade perspective, rich pixel architectural detail, flat bottom ground base ready for stage placement, bold uniform pure-black (#000000) outer silhouette outline (2% of character height), crisp hard edges, zero anti-aliasing halo, solid flat uniform bright neon chroma-key green screen (#00FF00) background, no shadows, no gradients, no grid lines, no text, no characters, no readable text.
```

#### 8. 🚉 復古火車站／公車亭 — `prop:bldg_station`
- **用途**：木造山牆屋頂老火車站，附掛鐘與售票窗口
- **規格**：比例 `16:9` ｜ 單張靜圖 ｜ 綠幕去背 (`#00FF00`)
```text
16-bit HD pixel art retro SNES/GBA arcade beat-em-up art, crisp square pixels, rich warm palette, no blur, no anti-aliasing. Side-scrolling 2.5D arcade standalone game building / landmark: Charming vintage Taiwanese wooden train station house with slate gable roof, hanging clock, blue steel platform shelter, ticket booth window. Clean front-elevation slight three-quarter arcade perspective, rich pixel architectural detail, flat bottom ground base ready for stage placement, bold uniform pure-black (#000000) outer silhouette outline (2% of character height), crisp hard edges, zero anti-aliasing halo, solid flat uniform bright neon chroma-key green screen (#00FF00) background, no shadows, no gradients, no grid lines, no text, no characters, no readable text.
```

#### 9. 🏯 古風城門／武館 — `prop:bldg_dojo_fort`
- **用途**：吞食天地風飛簷瓦頂武館／城門，配垂掛錦旗
- **規格**：比例 `4:3` ｜ 單張靜圖 ｜ 綠幕去背 (`#00FF00`)
```text
16-bit HD pixel art retro SNES/GBA arcade beat-em-up art, crisp square pixels, rich warm palette, no blur, no anti-aliasing. Side-scrolling 2.5D arcade standalone game building / landmark: Heroic East Asian martial arts dojo and fortified gatehouse inspired by Warriors of Fate, timber beams, curved tiled roof, hanging silk banners. Clean front-elevation slight three-quarter arcade perspective, rich pixel architectural detail, flat bottom ground base ready for stage placement, bold uniform pure-black (#000000) outer silhouette outline (2% of character height), crisp hard edges, zero anti-aliasing halo, solid flat uniform bright neon chroma-key green screen (#00FF00) background, no shadows, no gradients, no grid lines, no text, no characters, no readable text.
```

#### 10. 🗼 港口燈塔／瞭望塔 — `prop:bldg_lighthouse`
- **用途**：紅白條紋海港燈塔，含金色探照燈室與鐵欄杆
- **規格**：比例 `1:1` ｜ 單張靜圖 ｜ 綠幕去背 (`#00FF00`)
```text
16-bit HD pixel art retro SNES/GBA arcade beat-em-up art, crisp square pixels, rich warm palette, no blur, no anti-aliasing. Side-scrolling 2.5D arcade standalone game building / landmark: Crisp coastal white-and-red striped harbor lighthouse lookout tower with glowing golden beacon lantern room and iron balcony railing. Clean front-elevation slight three-quarter arcade perspective, rich pixel architectural detail, flat bottom ground base ready for stage placement, bold uniform pure-black (#000000) outer silhouette outline (2% of character height), crisp hard edges, zero anti-aliasing halo, solid flat uniform bright neon chroma-key green screen (#00FF00) background, no shadows, no gradients, no grid lines, no text, no characters, no readable text.
```

#### 11. 🏢 霓虹商店街騎樓 — `prop:bldg_shophouse`
- **用途**：台灣二層樓騎樓街屋立面，含柱列與抽象霓虹招牌
- **規格**：比例 `16:9` ｜ 單張靜圖 ｜ 綠幕去背 (`#00FF00`)
```text
16-bit HD pixel art retro SNES/GBA arcade beat-em-up art, crisp square pixels, rich warm palette, no blur, no anti-aliasing. Side-scrolling 2.5D arcade standalone game building / landmark: Classic two-story Taiwanese arcade-style shophouse row (qilou) with recessed covered walkway columns, mosaic tiles, glowing abstract neon box signs. Clean front-elevation slight three-quarter arcade perspective, rich pixel architectural detail, flat bottom ground base ready for stage placement, bold uniform pure-black (#000000) outer silhouette outline (2% of character height), crisp hard edges, zero anti-aliasing halo, solid flat uniform bright neon chroma-key green screen (#00FF00) background, no shadows, no gradients, no grid lines, no text, no characters, no readable text.
```

#### 12. 🏭 廢棄工廠／魔王基地 — `prop:bldg_factory_base`
- **用途**：生鏽鐵皮反派基地倉庫，含雙煙囪與螢光毒綠排風口
- **規格**：比例 `16:9` ｜ 單張靜圖 ｜ 綠幕去背 (`#00FF00`)
```text
16-bit HD pixel art retro SNES/GBA arcade beat-em-up art, crisp square pixels, rich warm palette, no blur, no anti-aliasing. Side-scrolling 2.5D arcade standalone game building / landmark: Ominous industrial villain hideout warehouse with rusted corrugated iron walls, twin smokestacks, hazard stripes, glowing green toxic vent lights. Clean front-elevation slight three-quarter arcade perspective, rich pixel architectural detail, flat bottom ground base ready for stage placement, bold uniform pure-black (#000000) outer silhouette outline (2% of character height), crisp hard edges, zero anti-aliasing halo, solid flat uniform bright neon chroma-key green screen (#00FF00) background, no shadows, no gradients, no grid lines, no text, no characters, no readable text.
```

#### 13. 🌳 校園涼亭／司令台 — `prop:bldg_pavilion`
- **用途**：校園角落斜頂涼亭與升旗司令台（附石椅與盆栽）
- **規格**：比例 `4:3` ｜ 單張靜圖 ｜ 綠幕去背 (`#00FF00`)
```text
16-bit HD pixel art retro SNES/GBA arcade beat-em-up art, crisp square pixels, rich warm palette, no blur, no anti-aliasing. Side-scrolling 2.5D arcade standalone game building / landmark: Sunny elementary school playground gazebo pavilion and flag podium with tiled pyramid roof, stone benches, potted plants. Clean front-elevation slight three-quarter arcade perspective, rich pixel architectural detail, flat bottom ground base ready for stage placement, bold uniform pure-black (#000000) outer silhouette outline (2% of character height), crisp hard edges, zero anti-aliasing halo, solid flat uniform bright neon chroma-key green screen (#00FF00) background, no shadows, no gradients, no grid lines, no text, no characters, no readable text.
```

#### 14. 🏰 奇幻城堡／終極要塞 — `prop:bldg_castle_fortress`
- **用途**：最終頭目關卡用的暗石堡壘與紫色尖塔鐵閘門
- **規格**：比例 `4:3` ｜ 單張靜圖 ｜ 綠幕去背 (`#00FF00`)
```text
16-bit HD pixel art retro SNES/GBA arcade beat-em-up art, crisp square pixels, rich warm palette, no blur, no anti-aliasing. Side-scrolling 2.5D arcade standalone game building / landmark: Towering retro arcade fantasy boss fortress castle keep with dark stone turrets, glowing purple upper spire, massive iron portcullis gate. Clean front-elevation slight three-quarter arcade perspective, rich pixel architectural detail, flat bottom ground base ready for stage placement, bold uniform pure-black (#000000) outer silhouette outline (2% of character height), crisp hard edges, zero anti-aliasing halo, solid flat uniform bright neon chroma-key green screen (#00FF00) background, no shadows, no gradients, no grid lines, no text, no characters, no readable text.
```

---

## 🌆 背景圖層（共 10 項）

| # | 名稱 | Key | 比例 | 連幀 / FPS | 背景需求 | 中文用途說明 |
| :---: | :--- | :--- | :---: | :---: | :---: | :--- |
| 1 | 完整場景：海星校門 | `background:stage_1` | `16:9` | 單圖 (1×1) | 實底滿版 | 第一關晴空海星國小校門完整橫向寬幅背景 |
| 2 | 完整場景：黃昏商店街 | `background:stage_2` | `16:9` | 單圖 (1×1) | 實底滿版 | 第二關夕陽金黃商店街完整橫向背景（怒之鐵拳氛圍） |
| 3 | 完整場景：決戰走廊 | `background:stage_3` | `16:9` | 單圖 (1×1) | 實底滿版 | 最終頭目關懷舊醫院長廊戲劇化聚光背景 |
| 4 | 🛣️ 道路／地面層 | `background:bg_road_tile` | `16:9` | 單圖 (1×1) | 實底滿版 | 可左右無縫拼接的 2.5D 可行走人行道與柏油路面 |
| 5 | 🌿 近景遮罩 (樹叢/圍欄) | `background:bg_foreground` | `16:9` | 單圖 (1×1) | 綠幕去背 `#00FF00` | 畫面最前景快速視差捲動用的樹叢與鐵圍欄（去背） |
| 6 | 🏫 中景建築 (校舍/店鋪) | `background:bg_midground` | `16:9` | 單圖 (1×1) | 綠幕去背 `#00FF00` | 角色後方連續水平捲動的校舍與店鋪剪影層（去背） |
| 7 | ⛰️ 遠景山嵐／城市 | `background:bg_farground` | `16:9` | 單圖 (1×1) | 實底滿版 | 緩慢視差捲動的遠處翠綠山巒與低矮城鎮天際線 |
| 8 | ☁️ 天空（晨光晴空） | `background:bg_sky_day` | `16:9` | 單圖 (1×1) | 實底滿版 | 明亮蔚藍晨光天空與澎鬆 16-bit 積雲（無縫背景） |
| 9 | 🌅 天空（黃昏晚霞） | `background:bg_sky_sunset` | `16:9` | 單圖 (1×1) | 實底滿版 | 金橙色與洋紅色層次晚霞雲層（無縫背景） |
| 10 | 🌙 天空（深夜霓虹） | `background:bg_sky_night` | `16:9` | 單圖 (1×1) | 實底滿版 | 深靛藍星空、彎月與夜間薄雲（無縫背景） |

### 完整提示詞明細

#### 1. 完整場景：海星校門 — `background:stage_1`
- **用途**：第一關晴空海星國小校門完整橫向寬幅背景
- **規格**：比例 `16:9` ｜ 單張靜圖 ｜ 實底滿版
```text
16-bit HD pixel art retro SNES/GBA arcade beat-em-up art, crisp square pixels, rich warm palette, no blur, no anti-aliasing. Side-scrolling 2.5D arcade background: Wide panoramic sunny Taiwanese elementary school entrance gate with warm stone archway, red brick pillars, ornate dark iron open gates, lush sunlit green trees, clean tiled sidewalk foreground. Layered parallax scenery with walkable foreground ground, dynamic lighting, no characters, no HUD text.
```

#### 2. 完整場景：黃昏商店街 — `background:stage_2`
- **用途**：第二關夕陽金黃商店街完整橫向背景（怒之鐵拳氛圍）
- **規格**：比例 `16:9` ｜ 單張靜圖 ｜ 實底滿版
```text
16-bit HD pixel art retro SNES/GBA arcade beat-em-up art, crisp square pixels, rich warm palette, no blur, no anti-aliasing. Side-scrolling 2.5D arcade background: Warm golden sunset Taiwanese retro shopping street with breakfast shops, glowing red lanterns, convenience store awnings, lush street trees, asphalt road with sidewalk. Layered parallax scenery with walkable foreground ground, dynamic lighting, no characters, no HUD text.
```

#### 3. 完整場景：決戰走廊 — `background:stage_3`
- **用途**：最終頭目關懷舊醫院長廊戲劇化聚光背景
- **規格**：比例 `16:9` ｜ 單張靜圖 ｜ 實底滿版
```text
16-bit HD pixel art retro SNES/GBA arcade beat-em-up art, crisp square pixels, rich warm palette, no blur, no anti-aliasing. Side-scrolling 2.5D arcade background: Dramatic retro hospital corridor with hanging overhead lamps casting bright warm light cones onto teal tiled floors, double doors with red cross emblem, atmospheric shadows. Layered parallax scenery with walkable foreground ground, dynamic lighting, no characters, no HUD text.
```

#### 4. 🛣️ 道路／地面層 — `background:bg_road_tile`
- **用途**：可左右無縫拼接的 2.5D 可行走人行道與柏油路面
- **規格**：比例 `16:9` ｜ 單張靜圖 ｜ 實底滿版
```text
16-bit HD pixel art retro SNES/GBA arcade beat-em-up art, crisp square pixels, rich warm palette, no blur, no anti-aliasing. Side-scrolling 2.5D arcade background layer: Walkable 2.5D beat-em-up paved tiled sidewalk and asphalt street floor, oblique top-down perspective, crisp curb stones, painted crosswalk stripes, subtle fallen leaves. Horizontally seamless tileable edges for side-scrolling parallax background, crisp retro composition, no characters, no HUD text.
```

#### 5. 🌿 近景遮罩 (樹叢/圍欄) — `background:bg_foreground`
- **用途**：畫面最前景快速視差捲動用的樹叢與鐵圍欄（去背）
- **規格**：比例 `16:9` ｜ 單張靜圖 ｜ 綠幕去背 (`#00FF00`)
```text
16-bit HD pixel art retro SNES/GBA arcade beat-em-up art, crisp square pixels, rich warm palette, no blur, no anti-aliasing. Side-scrolling 2.5D arcade parallax layer strip: Foreground parallax silhouettes of wrought-iron school fence, lush green bushes, wooden road signs and lamp base positioned along the lower edge. Solid flat uniform bright neon chroma-key green screen (#00FF00) upper sky background for transparent parallax layering, horizontally seamless left-right edges, no characters, no HUD text.
```

#### 6. 🏫 中景建築 (校舍/店鋪) — `background:bg_midground`
- **用途**：角色後方連續水平捲動的校舍與店鋪剪影層（去背）
- **規格**：比例 `16:9` ｜ 單張靜圖 ｜ 綠幕去背 (`#00FF00`)
```text
16-bit HD pixel art retro SNES/GBA arcade beat-em-up art, crisp square pixels, rich warm palette, no blur, no anti-aliasing. Side-scrolling 2.5D arcade parallax layer strip: Taiwanese elementary school red-brick classrooms, retro shop awnings, utility poles and awnings, mid-distance side-scrolling parallax architecture strip. Solid flat uniform bright neon chroma-key green screen (#00FF00) upper sky background for transparent parallax layering, horizontally seamless left-right edges, no characters, no HUD text.
```

#### 7. ⛰️ 遠景山嵐／城市 — `background:bg_farground`
- **用途**：緩慢視差捲動的遠處翠綠山巒與低矮城鎮天際線
- **規格**：比例 `16:9` ｜ 單張靜圖 ｜ 實底滿版
```text
16-bit HD pixel art retro SNES/GBA arcade beat-em-up art, crisp square pixels, rich warm palette, no blur, no anti-aliasing. Side-scrolling 2.5D arcade background layer: Distant misty green Taiwanese mountain range and low-rise town skyline silhouette with warm atmospheric perspective, no foreground road. Horizontally seamless tileable edges for side-scrolling parallax background, crisp retro composition, no characters, no HUD text.
```

#### 8. ☁️ 天空（晨光晴空） — `background:bg_sky_day`
- **用途**：明亮蔚藍晨光天空與澎鬆 16-bit 積雲（無縫背景）
- **規格**：比例 `16:9` ｜ 單張靜圖 ｜ 實底滿版
```text
16-bit HD pixel art retro SNES/GBA arcade beat-em-up art, crisp square pixels, rich warm palette, no blur, no anti-aliasing. Side-scrolling 2.5D arcade background layer: Pure bright azure morning sky with fluffy retro 16-bit cumulus pixel clouds, warm gentle sunlight glow, empty sky backdrop only. Horizontally seamless tileable edges for side-scrolling parallax background, crisp retro composition, no characters, no HUD text.
```

#### 9. 🌅 天空（黃昏晚霞） — `background:bg_sky_sunset`
- **用途**：金橙色與洋紅色層次晚霞雲層（無縫背景）
- **規格**：比例 `16:9` ｜ 單張靜圖 ｜ 實底滿版
```text
16-bit HD pixel art retro SNES/GBA arcade beat-em-up art, crisp square pixels, rich warm palette, no blur, no anti-aliasing. Side-scrolling 2.5D arcade background layer: Golden orange and warm magenta arcade sunset sky with dramatic layered pixel clouds, glowing low sun horizon, empty sky backdrop only. Horizontally seamless tileable edges for side-scrolling parallax background, crisp retro composition, no characters, no HUD text.
```

#### 10. 🌙 天空（深夜霓虹） — `background:bg_sky_night`
- **用途**：深靛藍星空、彎月與夜間薄雲（無縫背景）
- **規格**：比例 `16:9` ｜ 單張靜圖 ｜ 實底滿版
```text
16-bit HD pixel art retro SNES/GBA arcade beat-em-up art, crisp square pixels, rich warm palette, no blur, no anti-aliasing. Side-scrolling 2.5D arcade background layer: Deep indigo starry night sky with glowing crescent moon and dark atmospheric pixel clouds, empty sky backdrop only. Horizontally seamless tileable edges for side-scrolling parallax background, crisp retro composition, no characters, no HUD text.
```

---

## 🎁 道具與物件（共 12 項）

| # | 名稱 | Key | 比例 | 連幀 / FPS | 背景需求 | 中文用途說明 |
| :---: | :--- | :--- | :---: | :---: | :---: | :--- |
| 1 | 🍗 回血：大雞腿／便當 | `prop:item_hp_meal` | `1:1` | 單圖 (1×1) | 綠幕去背 `#00FF00` | 經典街機大補血食物（磁盤上的金黃烤大雞腿） |
| 2 | 🧋 回血：珍奶／蘋果 | `prop:item_hp_drink` | `1:1` | 單圖 (1×1) | 綠幕去背 `#00FF00` | 台味小補血道具（冰珍珠奶茶杯，帶光澤亮點） |
| 3 | ⭐ 補氣：星光徽章 | `prop:item_energy_star` | `1:1` | 單圖 (1×1) | 綠幕去背 `#00FF00` | 補滿特殊技／必殺氣槽的發光金色海星徽章 |
| 4 | 🪙 撿拾：金幣／寶石 | `prop:item_score_coin` | `1:1` | 單圖 (1×1) | 綠幕去背 `#00FF00` | 提升分數用的閃亮金幣與紅寶石獎勵道具 |
| 5 | 🔑 撿拾：關卡鑰匙 | `prop:item_key_quest` | `1:1` | 單圖 (1×1) | 綠幕去背 `#00FF00` | 開啟下一區門鎖或隱藏房的金色校門鑰匙 |
| 6 | 🏏 撿拾武器：球棒／鐵管 | `prop:item_weapon_bat` | `1:1` | 單圖 (1×1) | 綠幕去背 `#00FF00` | 經典怒之鐵拳風地面可撿拾木製球棒武器 |
| 7 | 🛢️ 可破壞：街機木桶 | `prop:prop_barrel` | `1:1` | 單圖 (1×1) | 綠幕去背 `#00FF00` | 可擊破掉出補血道具的鐵箍木桶 |
| 8 | 📦 可破壞：星光補給箱 | `prop:prop_crate` | `1:1` | 單圖 (1×1) | 綠幕去背 `#00FF00` | 印有金色星星徽章、擊破掉能量的木箱 |
| 9 | 🗑️ 可破壞：街頭鐵桶 | `prop:prop_trashcan` | `1:1` | 單圖 (1×1) | 綠幕去背 `#00FF00` | 附紅色警示條紋的街頭鋼製油桶，可掉武器 |
| 10 | 🥤 可破壞：復古販賣機 | `prop:prop_vending` | `1:1` | 單圖 (1×1) | 綠幕去背 `#00FF00` | 高血量台灣紅白飲料販賣機，打破必掉大補血 |
| 11 | 💎 可破壞：黃金寶箱 | `prop:prop_chest` | `1:1` | 單圖 (1×1) | 綠幕去背 `#00FF00` | 吞食天地風金邊寶箱，擊破可獲得大量分數金幣 |
| 12 | 💥 物件破壞連幀 | `prop:prop_barrel_break` | `16:9` | 4×1 (12 FPS) | 綠幕去背 `#00FF00` | 木桶被擊碎飛散木片與鐵環塵土的 4 格連幀 |

### 完整提示詞明細

#### 1. 🍗 回血：大雞腿／便當 — `prop:item_hp_meal`
- **用途**：經典街機大補血食物（磁盤上的金黃烤大雞腿）
- **規格**：比例 `1:1` ｜ 單張靜圖 ｜ 綠幕去背 (`#00FF00`)
```text
16-bit HD pixel art retro SNES/GBA arcade beat-em-up art, crisp square pixels, rich warm palette, no blur, no anti-aliasing. Single centered game sprite: Mouthwatering classic arcade health recovery food: golden roasted chicken drumstick on a ceramic plate with glossy pixel highlights, three-quarter view, bold uniform pure-black (#000000) outer silhouette outline (2% of character height), crisp hard edges, zero anti-aliasing halo, solid flat uniform bright neon chroma-key green screen (#00FF00) background, no shadows, no gradients, no grid lines, no text.
```

#### 2. 🧋 回血：珍奶／蘋果 — `prop:item_hp_drink`
- **用途**：台味小補血道具（冰珍珠奶茶杯，帶光澤亮點）
- **規格**：比例 `1:1` ｜ 單張靜圖 ｜ 綠幕去背 (`#00FF00`)
```text
16-bit HD pixel art retro SNES/GBA arcade beat-em-up art, crisp square pixels, rich warm palette, no blur, no anti-aliasing. Single centered game sprite: Taiwanese iced pearl milk tea cup with dark tapioca pearls and cute straw, arcade health pickup icon with crisp sparkle, three-quarter view, bold uniform pure-black (#000000) outer silhouette outline (2% of character height), crisp hard edges, zero anti-aliasing halo, solid flat uniform bright neon chroma-key green screen (#00FF00) background, no shadows, no gradients, no grid lines, no text.
```

#### 3. ⭐ 補氣：星光徽章 — `prop:item_energy_star`
- **用途**：補滿特殊技／必殺氣槽的發光金色海星徽章
- **規格**：比例 `1:1` ｜ 單張靜圖 ｜ 綠幕去背 (`#00FF00`)
```text
16-bit HD pixel art retro SNES/GBA arcade beat-em-up art, crisp square pixels, rich warm palette, no blur, no anti-aliasing. Single centered game sprite: Radiant golden five-pointed starfish energy emblem pickup glowing with bright cyan-gold aura for special meter refill, three-quarter view, bold uniform pure-black (#000000) outer silhouette outline (2% of character height), crisp hard edges, zero anti-aliasing halo, solid flat uniform bright neon chroma-key green screen (#00FF00) background, no shadows, no gradients, no grid lines, no text.
```

#### 4. 🪙 撿拾：金幣／寶石 — `prop:item_score_coin`
- **用途**：提升分數用的閃亮金幣與紅寶石獎勵道具
- **規格**：比例 `1:1` ｜ 單張靜圖 ｜ 綠幕去背 (`#00FF00`)
```text
16-bit HD pixel art retro SNES/GBA arcade beat-em-up art, crisp square pixels, rich warm palette, no blur, no anti-aliasing. Single centered game sprite: Shiny retro arcade gold coin and faceted crimson ruby gem treasure cluster, crisp specular highlights, three-quarter view, bold uniform pure-black (#000000) outer silhouette outline (2% of character height), crisp hard edges, zero anti-aliasing halo, solid flat uniform bright neon chroma-key green screen (#00FF00) background, no shadows, no gradients, no grid lines, no text.
```

#### 5. 🔑 撿拾：關卡鑰匙 — `prop:item_key_quest`
- **用途**：開啟下一區門鎖或隱藏房的金色校門鑰匙
- **規格**：比例 `1:1` ｜ 單張靜圖 ｜ 綠幕去背 (`#00FF00`)
```text
16-bit HD pixel art retro SNES/GBA arcade beat-em-up art, crisp square pixels, rich warm palette, no blur, no anti-aliasing. Single centered game sprite: Ornate golden elementary school gate master key with blue ribbon tag, collectible stage pickup, three-quarter view, bold uniform pure-black (#000000) outer silhouette outline (2% of character height), crisp hard edges, zero anti-aliasing halo, solid flat uniform bright neon chroma-key green screen (#00FF00) background, no shadows, no gradients, no grid lines, no text.
```

#### 6. 🏏 撿拾武器：球棒／鐵管 — `prop:item_weapon_bat`
- **用途**：經典怒之鐵拳風地面可撿拾木製球棒武器
- **規格**：比例 `1:1` ｜ 單張靜圖 ｜ 綠幕去背 (`#00FF00`)
```text
16-bit HD pixel art retro SNES/GBA arcade beat-em-up art, crisp square pixels, rich warm palette, no blur, no anti-aliasing. Single centered game sprite: Classic Streets of Rage pickup weapon: wrapped wooden baseball bat angled diagonally with crisp shine, three-quarter view, bold uniform pure-black (#000000) outer silhouette outline (2% of character height), crisp hard edges, zero anti-aliasing halo, solid flat uniform bright neon chroma-key green screen (#00FF00) background, no shadows, no gradients, no grid lines, no text.
```

#### 7. 🛢️ 可破壞：街機木桶 — `prop:prop_barrel`
- **用途**：可擊破掉出補血道具的鐵箍木桶
- **規格**：比例 `1:1` ｜ 單張靜圖 ｜ 綠幕去背 (`#00FF00`)
```text
16-bit HD pixel art retro SNES/GBA arcade beat-em-up art, crisp square pixels, rich warm palette, no blur, no anti-aliasing. Single centered game sprite: Destructible wooden arcade barrel with dark iron bands and warm woodgrain shading, three-quarter view, bold uniform pure-black (#000000) outer silhouette outline (2% of character height), crisp hard edges, zero anti-aliasing halo, solid flat uniform bright neon chroma-key green screen (#00FF00) background, no shadows, no gradients, no grid lines, no text.
```

#### 8. 📦 可破壞：星光補給箱 — `prop:prop_crate`
- **用途**：印有金色星星徽章、擊破掉能量的木箱
- **規格**：比例 `1:1` ｜ 單張靜圖 ｜ 綠幕去背 (`#00FF00`)
```text
16-bit HD pixel art retro SNES/GBA arcade beat-em-up art, crisp square pixels, rich warm palette, no blur, no anti-aliasing. Single centered game sprite: Sturdy wooden supply crate stamped with a golden star emblem, three-quarter arcade view, three-quarter view, bold uniform pure-black (#000000) outer silhouette outline (2% of character height), crisp hard edges, zero anti-aliasing halo, solid flat uniform bright neon chroma-key green screen (#00FF00) background, no shadows, no gradients, no grid lines, no text.
```

#### 9. 🗑️ 可破壞：街頭鐵桶 — `prop:prop_trashcan`
- **用途**：附紅色警示條紋的街頭鋼製油桶，可掉武器
- **規格**：比例 `1:1` ｜ 單張靜圖 ｜ 綠幕去背 (`#00FF00`)
```text
16-bit HD pixel art retro SNES/GBA arcade beat-em-up art, crisp square pixels, rich warm palette, no blur, no anti-aliasing. Single centered game sprite: Retro steel street oil drum trash can with red hazard stripe and dented lid, three-quarter view, bold uniform pure-black (#000000) outer silhouette outline (2% of character height), crisp hard edges, zero anti-aliasing halo, solid flat uniform bright neon chroma-key green screen (#00FF00) background, no shadows, no gradients, no grid lines, no text.
```

#### 10. 🥤 可破壞：復古販賣機 — `prop:prop_vending`
- **用途**：高血量台灣紅白飲料販賣機，打破必掉大補血
- **規格**：比例 `1:1` ｜ 單張靜圖 ｜ 綠幕去背 (`#00FF00`)
```text
16-bit HD pixel art retro SNES/GBA arcade beat-em-up art, crisp square pixels, rich warm palette, no blur, no anti-aliasing. Single centered game sprite: Classic red and white retro Taiwanese drink vending machine with glowing display cans, three-quarter view, bold uniform pure-black (#000000) outer silhouette outline (2% of character height), crisp hard edges, zero anti-aliasing halo, solid flat uniform bright neon chroma-key green screen (#00FF00) background, no shadows, no gradients, no grid lines, no text.
```

#### 11. 💎 可破壞：黃金寶箱 — `prop:prop_chest`
- **用途**：吞食天地風金邊寶箱，擊破可獲得大量分數金幣
- **規格**：比例 `1:1` ｜ 單張靜圖 ｜ 綠幕去背 (`#00FF00`)
```text
16-bit HD pixel art retro SNES/GBA arcade beat-em-up art, crisp square pixels, rich warm palette, no blur, no anti-aliasing. Single centered game sprite: Ornate arcade treasure chest with gold trim inspired by Warriors of Fate, three-quarter view, bold uniform pure-black (#000000) outer silhouette outline (2% of character height), crisp hard edges, zero anti-aliasing halo, solid flat uniform bright neon chroma-key green screen (#00FF00) background, no shadows, no gradients, no grid lines, no text.
```

#### 12. 💥 物件破壞連幀 — `prop:prop_barrel_break`
- **用途**：木桶被擊碎飛散木片與鐵環塵土的 4 格連幀
- **規格**：比例 `16:9` ｜ 4×1 連幀 · 12 FPS ｜ 綠幕去背 (`#00FF00`)
```text
16-bit HD pixel art retro SNES/GBA arcade beat-em-up art, crisp square pixels, rich warm palette, no blur, no anti-aliasing. 2D character/effect animation sprite sheet in lossless PNG quality, 4 sequential frames in an exact equal-sized 4x1 grid (left-to-right, top-to-bottom), consistent character scale, feature anchoring, and aligned foot baseline across every frame, at least 15% safety padding per cell, zero cross-cell clipping. Subject & action: Wooden arcade barrel shattering into flying planks, iron bands, and dust puffs across 4 sequential destruction frames. All frames uniformly facing consistent angle, bold uniform pure-black (#000000) outer silhouette outline (2% of character height), crisp hard edges, zero anti-aliasing halo, solid flat uniform bright neon chroma-key green screen (#00FF00) background, no shadows, no gradients, no grid lines, no text.
```

---

## ✨ 特效與 UI（共 12 項）

| # | 名稱 | Key | 比例 | 連幀 / FPS | 背景需求 | 中文用途說明 |
| :---: | :--- | :--- | :---: | :---: | :---: | :--- |
| 1 | 💥 打擊火花連幀 | `prop:vfx_hit_spark` | `16:9` | 4×1 (14 FPS) | 綠幕去背 `#00FF00` | 拳腳命中敵人瞬間爆開的金白色星形打擊火花 4 格 |
| 2 | 🌪️ 斬擊／旋風特效 | `prop:vfx_slash_wave` | `16:9` | 4×2 (14 FPS) | 綠幕去背 `#00FF00` | 青金色新月斬擊與旋風氣流拖尾連幀 8 格 |
| 3 | 🔥 爆炸煙塵連幀 | `prop:vfx_explosion` | `16:9` | 4×2 (12 FPS) | 綠幕去背 `#00FF00` | 白黃核心膨脹為橙紅火焰與灰煙的街機爆炸 8 格 |
| 4 | 💚 補血／升級光環 | `prop:vfx_heal_aura` | `16:9` | 4×1 (10 FPS) | 綠幕去背 `#00FF00` | 吃到補血道具時上升的翠綠十字與金光環 4 格 |
| 5 | 💨 衝刺／落地煙塵 | `prop:vfx_dust_puff` | `16:9` | 4×1 (12 FPS) | 綠幕去背 `#00FF00` | 角色起跑、急停或跳躍落地時腳邊揚起的 4 格像素煙塵 |
| 6 | 🛡️ 格擋防禦波紋 | `prop:vfx_guard_ring` | `16:9` | 4×1 (12 FPS) | 綠幕去背 `#00FF00` | 防禦成功瞬間擴散的 4 格青白色能量護盾波紋 |
| 7 | ⚡ 必殺全屏閃光 | `prop:vfx_super_flash` | `16:9` | 4×1 (14 FPS) | 綠幕去背 `#00FF00` | 發動超必殺技或擊破頭目時的 4 格放射狀星芒閃光特效 |
| 8 | 🖼️ 主角頭像 (HUD) | `ui:ui_portrait_hero` | `1:1` | 單圖 (1×1) | 實底滿版 | HUD 左上角主角血條旁顯示的方形特寫頭像 |
| 9 | ☠️ 頭目頭像 (HUD) | `ui:ui_portrait_boss` | `1:1` | 單圖 (1×1) | 實底滿版 | 頭目戰血條旁顯示的邪惡頭目方形特寫頭像 |
| 10 | ➡️ GO! 前進箭頭 | `ui:ui_go_arrow` | `16:9` | 單圖 (1×1) | 綠幕去背 `#00FF00` | 清空敵人波次時閃爍提示往前推進的街機箭頭（去背） |
| 11 | ❤️ 街機血條外框 (HUD) | `ui:ui_hp_frame` | `16:9` | 單圖 (1×1) | 綠幕去背 `#00FF00` | 復古 16-bit 橫向卷軸主角血量條與能量條金屬外框（含左側頭像槽，無文字） |
| 12 | 🏆 過關獎章／星等 | `ui:ui_rank_medal` | `1:1` | 單圖 (1×1) | 綠幕去背 `#00FF00` | 關卡結算畫面用的閃耀金色五角星勝利徽章（可去背疊加） |

### 完整提示詞明細

#### 1. 💥 打擊火花連幀 — `prop:vfx_hit_spark`
- **用途**：拳腳命中敵人瞬間爆開的金白色星形打擊火花 4 格
- **規格**：比例 `16:9` ｜ 4×1 連幀 · 14 FPS ｜ 綠幕去背 (`#00FF00`)
```text
16-bit HD pixel art retro SNES/GBA arcade beat-em-up art, crisp square pixels, rich warm palette, no blur, no anti-aliasing. 2D character/effect animation sprite sheet in lossless PNG quality, 4 sequential frames in an exact equal-sized 4x1 grid (left-to-right, top-to-bottom), consistent character scale, feature anchoring, and aligned foot baseline across every frame, at least 15% safety padding per cell, zero cross-cell clipping. Subject & action: Bright golden-white arcade beat-em-up punch impact star burst expanding and fading into sharp sparks. All frames uniformly facing consistent angle, bold uniform pure-black (#000000) outer silhouette outline (2% of character height), crisp hard edges, zero anti-aliasing halo, solid flat uniform bright neon chroma-key green screen (#00FF00) background, no shadows, no gradients, no grid lines, no text.
```

#### 2. 🌪️ 斬擊／旋風特效 — `prop:vfx_slash_wave`
- **用途**：青金色新月斬擊與旋風氣流拖尾連幀 8 格
- **規格**：比例 `16:9` ｜ 4×2 連幀 · 14 FPS ｜ 綠幕去背 (`#00FF00`)
```text
16-bit HD pixel art retro SNES/GBA arcade beat-em-up art, crisp square pixels, rich warm palette, no blur, no anti-aliasing. 2D character/effect animation sprite sheet in lossless PNG quality, 8 sequential frames in an exact equal-sized 4x2 grid (left-to-right, top-to-bottom), consistent character scale, feature anchoring, and aligned foot baseline across every frame, at least 15% safety padding per cell, zero cross-cell clipping. Subject & action: Dynamic glowing cyan and gold crescent slash wave and spinning hurricane vortex trail effect. All frames uniformly facing consistent angle, bold uniform pure-black (#000000) outer silhouette outline (2% of character height), crisp hard edges, zero anti-aliasing halo, solid flat uniform bright neon chroma-key green screen (#00FF00) background, no shadows, no gradients, no grid lines, no text.
```

#### 3. 🔥 爆炸煙塵連幀 — `prop:vfx_explosion`
- **用途**：白黃核心膨脹為橙紅火焰與灰煙的街機爆炸 8 格
- **規格**：比例 `16:9` ｜ 4×2 連幀 · 12 FPS ｜ 綠幕去背 (`#00FF00`)
```text
16-bit HD pixel art retro SNES/GBA arcade beat-em-up art, crisp square pixels, rich warm palette, no blur, no anti-aliasing. 2D character/effect animation sprite sheet in lossless PNG quality, 8 sequential frames in an exact equal-sized 4x2 grid (left-to-right, top-to-bottom), consistent character scale, feature anchoring, and aligned foot baseline across every frame, at least 15% safety padding per cell, zero cross-cell clipping. Subject & action: Classic 16-bit fiery arcade explosion blossoming from bright white-yellow core into orange flames and gray smoke puffs. All frames uniformly facing consistent angle, bold uniform pure-black (#000000) outer silhouette outline (2% of character height), crisp hard edges, zero anti-aliasing halo, solid flat uniform bright neon chroma-key green screen (#00FF00) background, no shadows, no gradients, no grid lines, no text.
```

#### 4. 💚 補血／升級光環 — `prop:vfx_heal_aura`
- **用途**：吃到補血道具時上升的翠綠十字與金光環 4 格
- **規格**：比例 `16:9` ｜ 4×1 連幀 · 10 FPS ｜ 綠幕去背 (`#00FF00`)
```text
16-bit HD pixel art retro SNES/GBA arcade beat-em-up art, crisp square pixels, rich warm palette, no blur, no anti-aliasing. 2D character/effect animation sprite sheet in lossless PNG quality, 4 sequential frames in an exact equal-sized 4x1 grid (left-to-right, top-to-bottom), consistent character scale, feature anchoring, and aligned foot baseline across every frame, at least 15% safety padding per cell, zero cross-cell clipping. Subject & action: Ascending emerald green healing crosses and sparkling golden level-up aura rings. All frames uniformly facing consistent angle, bold uniform pure-black (#000000) outer silhouette outline (2% of character height), crisp hard edges, zero anti-aliasing halo, solid flat uniform bright neon chroma-key green screen (#00FF00) background, no shadows, no gradients, no grid lines, no text.
```

#### 5. 💨 衝刺／落地煙塵 — `prop:vfx_dust_puff`
- **用途**：角色起跑、急停或跳躍落地時腳邊揚起的 4 格像素煙塵
- **規格**：比例 `16:9` ｜ 4×1 連幀 · 12 FPS ｜ 綠幕去背 (`#00FF00`)
```text
16-bit HD pixel art retro SNES/GBA arcade beat-em-up art, crisp square pixels, rich warm palette, no blur, no anti-aliasing. 2D character/effect animation sprite sheet in lossless PNG quality, 4 sequential frames in an exact equal-sized 4x1 grid (left-to-right, top-to-bottom), consistent character scale, feature anchoring, and aligned foot baseline across every frame, at least 15% safety padding per cell, zero cross-cell clipping. Subject & action: Crisp 16-bit cartoon pixel dust cloud puffs kicking up from ground impact and dissipating across 4 sequential frames. All frames uniformly facing consistent angle, bold uniform pure-black (#000000) outer silhouette outline (2% of character height), crisp hard edges, zero anti-aliasing halo, solid flat uniform bright neon chroma-key green screen (#00FF00) background, no shadows, no gradients, no grid lines, no text.
```

#### 6. 🛡️ 格擋防禦波紋 — `prop:vfx_guard_ring`
- **用途**：防禦成功瞬間擴散的 4 格青白色能量護盾波紋
- **規格**：比例 `16:9` ｜ 4×1 連幀 · 12 FPS ｜ 綠幕去背 (`#00FF00`)
```text
16-bit HD pixel art retro SNES/GBA arcade beat-em-up art, crisp square pixels, rich warm palette, no blur, no anti-aliasing. 2D character/effect animation sprite sheet in lossless PNG quality, 4 sequential frames in an exact equal-sized 4x1 grid (left-to-right, top-to-bottom), consistent character scale, feature anchoring, and aligned foot baseline across every frame, at least 15% safety padding per cell, zero cross-cell clipping. Subject & action: Bright cyan-and-white hexagonal arcade guard barrier flash expanding outward with crisp energy sparks across 4 frames. All frames uniformly facing consistent angle, bold uniform pure-black (#000000) outer silhouette outline (2% of character height), crisp hard edges, zero anti-aliasing halo, solid flat uniform bright neon chroma-key green screen (#00FF00) background, no shadows, no gradients, no grid lines, no text.
```

#### 7. ⚡ 必殺全屏閃光 — `prop:vfx_super_flash`
- **用途**：發動超必殺技或擊破頭目時的 4 格放射狀星芒閃光特效
- **規格**：比例 `16:9` ｜ 4×1 連幀 · 14 FPS ｜ 綠幕去背 (`#00FF00`)
```text
16-bit HD pixel art retro SNES/GBA arcade beat-em-up art, crisp square pixels, rich warm palette, no blur, no anti-aliasing. 2D character/effect animation sprite sheet in lossless PNG quality, 4 sequential frames in an exact equal-sized 4x1 grid (left-to-right, top-to-bottom), consistent character scale, feature anchoring, and aligned foot baseline across every frame, at least 15% safety padding per cell, zero cross-cell clipping. Subject & action: Dramatic golden-magenta radial super-move activation star burst and speedline flash across 4 high-impact frames. All frames uniformly facing consistent angle, bold uniform pure-black (#000000) outer silhouette outline (2% of character height), crisp hard edges, zero anti-aliasing halo, solid flat uniform bright neon chroma-key green screen (#00FF00) background, no shadows, no gradients, no grid lines, no text.
```

#### 8. 🖼️ 主角頭像 (HUD) — `ui:ui_portrait_hero`
- **用途**：HUD 左上角主角血條旁顯示的方形特寫頭像
- **規格**：比例 `1:1` ｜ 單張靜圖 ｜ 實底滿版
```text
16-bit HD pixel art retro SNES/GBA arcade beat-em-up art, crisp square pixels, rich warm palette, no blur, no anti-aliasing. Crisp retro 16-bit arcade HUD portrait/emblem: Retro 16-bit arcade HUD square character portrait close-up of cheerful Taiwanese elementary school girl heroine in green track uniform, confident smile, navy blue framed backdrop, no text. Sharp silhouette, strong lighting contrast, clean framed composition, no watermark text.
```

#### 9. ☠️ 頭目頭像 (HUD) — `ui:ui_portrait_boss`
- **用途**：頭目戰血條旁顯示的邪惡頭目方形特寫頭像
- **規格**：比例 `1:1` ｜ 單張靜圖 ｜ 實底滿版
```text
16-bit HD pixel art retro SNES/GBA arcade beat-em-up art, crisp square pixels, rich warm palette, no blur, no anti-aliasing. Crisp retro 16-bit arcade HUD portrait/emblem: Retro 16-bit arcade HUD square boss portrait close-up of toxic green and purple virus overlord with glowing red eyes, ominous dark purple backdrop, no text. Sharp silhouette, strong lighting contrast, clean framed composition, no watermark text.
```

#### 10. ➡️ GO! 前進箭頭 — `ui:ui_go_arrow`
- **用途**：清空敵人波次時閃爍提示往前推進的街機箭頭（去背）
- **規格**：比例 `16:9` ｜ 單張靜圖 ｜ 綠幕去背 (`#00FF00`)
```text
16-bit HD pixel art retro SNES/GBA arcade beat-em-up art, crisp square pixels, rich warm palette, no blur, no anti-aliasing. Single centered game sprite: Chunky bold red-and-gold retro arcade beat-em-up right-pointing flashing arrow icon with bold pure-black outline, clean graphic emblem, no extra background scenery, front-facing emblem, bold uniform pure-black (#000000) outer silhouette outline (2% of character height), crisp hard edges, zero anti-aliasing halo, solid flat uniform bright neon chroma-key green screen (#00FF00) background, no shadows, no gradients, no grid lines, no text.
```

#### 11. ❤️ 街機血條外框 (HUD) — `ui:ui_hp_frame`
- **用途**：復古 16-bit 橫向卷軸主角血量條與能量條金屬外框（含左側頭像槽，無文字）
- **規格**：比例 `16:9` ｜ 單張靜圖 ｜ 綠幕去背 (`#00FF00`)
```text
16-bit HD pixel art retro SNES/GBA arcade beat-em-up art, crisp square pixels, rich warm palette, no blur, no anti-aliasing. Single centered game sprite: Classic 16-bit SNES arcade beat-em-up golden beveled metallic HUD health bar and special energy gauge frame with left square portrait socket, empty bar channels, no text, front-facing emblem, bold uniform pure-black (#000000) outer silhouette outline (2% of character height), crisp hard edges, zero anti-aliasing halo, solid flat uniform bright neon chroma-key green screen (#00FF00) background, no shadows, no gradients, no grid lines, no text.
```

#### 12. 🏆 過關獎章／星等 — `ui:ui_rank_medal`
- **用途**：關卡結算畫面用的閃耀金色五角星勝利徽章（可去背疊加）
- **規格**：比例 `1:1` ｜ 單張靜圖 ｜ 綠幕去背 (`#00FF00`)
```text
16-bit HD pixel art retro SNES/GBA arcade beat-em-up art, crisp square pixels, rich warm palette, no blur, no anti-aliasing. Single centered game sprite: Gleaming golden retro arcade stage-clear victory ribbon medal featuring a radiant five-pointed star emblem, crisp pixel highlights, no text, front-facing emblem, bold uniform pure-black (#000000) outer silhouette outline (2% of character height), crisp hard edges, zero anti-aliasing halo, solid flat uniform bright neon chroma-key green screen (#00FF00) background, no shadows, no gradients, no grid lines, no text.
```

---
