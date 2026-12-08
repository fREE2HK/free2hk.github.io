# Pulse Anything Rhythm `v0.37c0347`

> **Anything Can Drive the Beat** —— A pure front-end, browser-audio-driven 4-key / 6-key rhythm game.

[English](#features) | [繁體中文](#繁體中文說明)

* **Play Online**: [https://free2hk.github.io/](https://www.google.com/search?q=https%3A%2F%2Fwww.google.com%2Furl%3Fsa%3DE%26source%3Dgmail%26q%3Dhttps%3A%2F%2Ffree2hk.github.io%2F)
* **GitHub Repository**: <https://github.com/fREE2HK/free2hk.github.io/tree/main>
* **Sister Project**: [🎸 Try Guitar Anything Rhythm](https://free2hk.github.io/Guitar-Anything-Rhythm/)
* **Recommended Browsers**: Desktop **Google Chrome** or **Microsoft Edge** on Windows / macOS (full support for browser tab audio capture and low-latency Web Audio API)

---

## Features

### 1. Bilingual UI (`繁中 / EN`) & Three-Column Arcade Layout
* **Auto Language Detection & Toggle**: Automatically detects the visitor's browser language (`English` or `Traditional Chinese`) on load, with a one-click **`繁中 / EN`** toggle in the top bar.
* **Balanced 3-Column Workspace**: Audio source, themes, live performance meter, quick shortcuts, and the Guitar Anything Rhythm portal on the left; an enlarged **705px** playfield with track progress and hit stats in the center; and enlarged controls, icon-based SFX presets, framed difficulty selector, and transport buttons on the right.
* **4 Visual Themes**: Switch anytime between **Cyber Neon (賽博霓虹)**, **Inferno Gold (烈焰紅金)**, **Aurora Mint (極光翠綠)**, and **Sakura Pulse (櫻花粉紫)** — updating note colors, lane beams, hold gauges, and buttons together.

### 2. Three Audio Sources — Play Anywhere
* **Built-in Synth Tracks (12 Original Tracks)**: Ready to play immediately with no file uploads or permissions required, featuring 12 synthesized electronic tracks from 92 to 160 BPM.
* **Local Audio Files**: Supports `MP3`, `WAV`, `OGG`, `M4A`, and more with real-time spectral energy analysis.
* **Browser Tab Audio Capture**: On `https://` pages, capture live audio from any other browser tab (such as YouTube or Spotify Web) and customize the displayed title via **Set Name** (`設定曲名`).

### 3. Smart Spectral Detection (`v0.37` Adaptive Engine)
* **4-Key & 6-Key Modes**: Switch between **4-Key (`D` `F` `J` `K`)** and **6-Key (`S` `D` `F` `J` `K` `L`)** with enlarged on-screen touch/click buttons.
* **Full Band & Vocal Only (`300–3,600 Hz`)**: Choose full-band beat tracking or filter out bass kicks and cymbals to focus purely on vocal frequencies (hover `?` below each button for detailed frequency bands).
* **Adaptive & Balanced Charting**: Uses an **18-frame** moving average with a **2-second** dynamic floor (`0.45x–1.20x`), **Lane Balancing** (prevents single-lane repetition), **Global Min-Gap**, and **Sparse-Gap Fill** (prevents long silent stretches during sustained/compressed passages).

### 4. Optional Accent Hold Notes (Default: OFF)
* **Toggleable Gameplay**: Enable or disable **`⏳ Hold Notes`** anytime right beside the Start button (default `OFF`).
* **Dynamic Length & Clean Spacing**: Appears occasionally as a `0.38s–1.45s` accent synced to BPM or energy (5s+ cooldown, max 1 active hold at a time, and never overlaps extra tap notes on the same lane).
* **Lane-Colored Charge Gauge & Finish Burst**: Holding displays a lane-colored circular progress gauge (`0% → 100%`) centered below the judgment line with rising tick SFX, culminating in a full-height lightning and 28-particle burst (`HOLD +100`).

### 5. Five Difficulty Levels
| Difficulty | Lane Cooldown | Global Min-Gap | Max Notes / Frame | Sparse-Gap Fill | Default Speed | Notes |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **Easy** | `0.34s` | `0.18s` | 1 | `0.85s` | `420 px/s` | Great for learning |
| **Normal** | `0.22s` | `0.11s` | 2 | `0.55s` | `520 px/s` | Balanced default |
| **Hard** | `0.14s` | `0.075s` | 2 | `0.36s` | `660 px/s` | Fast & responsive |
| **Nightmare (惡夢)** | `0.10s` | `0.055s` | 3 | `0.24s` | `720 px/s` | High-density chords |
| **Hell (地獄)** | `0.08s` | `0.04s` | 4 | `0.16s` | `780 px/s` | **6-Key mode only** |

### 6. 10 Icon-Based Unified Hit SFX & Audio Sync
* **10 Distinct Hit Sound Presets**: Audition and apply a unified key sound across all lanes — Woodblock (`🎵`), Kick (`🥁`), Bell (`🔔`), Laser (`⚡`), Clap (`👏`), Mech Switch (`⌨️`), 8-Bit Coin (`👾`), Hi-Hat (`💿`), Kalimba (`🎹`), and 808 Cowbell (`🛎️`).
* **Independent Dual Volume**: Main Volume defaults to `40%` for Built-in Synth / Local Files and `0%` for Browser Tab Capture. Hit SFX has its own toggle and volume slider unaffected by Main Volume.
* **Lookahead Audio Sync**: Adjust timing offset in **100 ms** steps from `-1000 ms` (advance) to `+1000 ms` (delay).

### 7. Live Performance Meter, Quick Controls & Secret Protocol
* **Live Performance Meter**: Displays real-time **NPS** (notes per second), **Combo Multiplier** (`1.0x–3.0x`), and rolling **Average Timing Offset (ms)** with a visual early/late indicator bar.
* **Quick Controls**: Press `Space` to Pause/Resume, `R` for Quick Restart, or click **Toggle Fullscreen** (`切換全螢幕遊玩`).
* **Arcade Hit FX & Easter Egg**: Full-height neon lightning arcs, boosted particle bursts, shockwaves, screen shake, Fever border auras (`20+` / `50+` Combo), social sharing buttons (FB / Threads / IG / X / Copy Link), and a hidden `[ SECRET_PROTOCOL // KONAMI CODE ]` Autoplay Easter egg.

## How to Play

1. **Choose an Audio Source**: Select **Built-in Synth**, upload a **Local Audio File**, or click **Browser Tab** and check **"Share tab audio"** in the prompt.
2. **Customize Mode, Theme & SFX**: Pick **4-Key** or **6-Key**, **Full Band** or **Vocal Only**, choose a theme, difficulty, optional **Hold Notes**, and audition your favorite hit sound.
3. **Start Playing**: Click **▶ Start** (`▶ 開始遊戲`) and press `D F J K` / `S D F J K L` (or tap the on-screen keys) when notes reach the judgment line.
4. **Fine-Tune Timing**: Watch your **Avg Offset** on the left panel and adjust the **100 ms** sync slider if needed.

## Credits & License

* **Game Framework Concept**: `fREE2HK`
* **Last Updated**: `2026/12/09` (`v0.37c0347`)
* All visual effects and HTML/JS source code in this game were created by AI purely for personal entertainment and must not be used for commercial purposes.
* Anyone is welcome to modify, copy, or redistribute this HTML game, provided that the original game framework creator's name (`fREE2HK`) is retained.

---

# 繁體中文說明

> **萬物皆可擷取節奏** —— 一款純前端、由瀏覽器音訊即時驅動的 4 鍵／6 鍵音樂節奏遊戲。

* **線上遊玩**：[https://free2hk.github.io/](https://www.google.com/search?q=https%3A%2F%2Fwww.google.com%2Furl%3Fsa%3DE%26source%3Dgmail%26q%3Dhttps%3A%2F%2Ffree2hk.github.io%2F)
* **GitHub 專案主頁**：<https://github.com/fREE2HK/free2hk.github.io/tree/main>
* **關聯姊妹作**：[🎸 試玩 Guitar Anything Rhythm](https://free2hk.github.io/Guitar-Anything-Rhythm/)
* **建議瀏覽器**：Windows / macOS 桌面版 **Google Chrome** 或 **Microsoft Edge**（完整支援分頁音訊擷取與低延遲 Web Audio API）

## 遊戲特點

### 1. 自動雙語介面（`繁中 / EN`）與三欄式街機排版
* **自動偵測瀏覽器語系**：頁面載入時會自動依玩家瀏覽器語言顯示繁體中文或全英文介面，並可隨時點擊頂部 **`繁中 / EN`** 按鈕一鍵切換。
* **三欄式桌面配置**：左側集中「音樂來源、視覺主題、即時節奏表現分析、單鍵快捷控制與 Guitar Anything Rhythm 傳送門」；中央為加高 50%（`705px`）的寬敞遊玩區與進度統計；右側則為放大按鈕的「按鍵模式與同步設定」面板，頂部右側將分享欄整齊堆疊於 `SCORE / COMBO / ACC` 上方。
* **四套視覺主題配色**：可隨時一鍵切換 **賽博霓虹**、**烈焰紅金**、**極光翠綠**、**櫻花粉紫**，軌道音符、光柱、蓄力光環與下方按鍵會同步換色。

### 2. 三種音樂來源，隨時開打
* **內建電音（12 首原創曲目）**：無需上傳檔案或任何權限，內建 92–160 BPM 多種電子風格合成曲目，開啟即可試玩。
* **本機音樂檔**：支援匯入 `MP3`、`WAV`、`OGG`、`M4A` 等常見音訊格式，系統會即時分析音訊頻譜能量並自動生成對應譜面。
* **瀏覽器分頁音訊擷取**：在 `https://` 網址下，可透過「擷取瀏覽器分頁音訊」直接同步另一個分頁播放的音樂（如 YouTube、Spotify Web 等），並可透過頁面上方的「設定曲名」自訂顯示曲目名稱。

### 3. 智慧頻譜偵測引擎（`v0.37` 自適應演算法）
* **4 鍵／6 鍵雙模式**：支援 **4 鍵（`D` `F` `J` `K`）** 與 **6 鍵（`S` `D` `F` `J` `K` `L`）**，下方觸控／滑鼠按鍵採放大簡潔字體。
* **全頻段（Full Band）與純人聲（Vocal Only）**：全頻段依鼓組與旋律分軌；純人聲則過濾低頻大鼓與高頻鈸聲，專注擷取 `300–3,600 Hz` 人聲旋律打拍子（滑鼠移至 `?` 下方即可查看完整頻率與取樣參數）。
* **自適應平衡機制**：採用 **18 幀**移動平均與近 **2 秒**動態門檻縮放（`0.45x–1.20x`），搭配**軌道負載平衡**（避免單軌連發）、**全域最短間隔**與**稀疏補拍保護**（防止平穩段落出現大段空白）。

### 4. 可選點綴式「長按音符（Hold Notes）」（預設關閉）
* **自由開關**：可在「▶ 開始遊戲」旁點擊 **`⏳ 長按音符`** 隨時切換開關（預設關閉）。
* **動態長短與防重疊**：開啟後僅於強拍偶爾點綴出現（`0.38–1.45 秒` 依 BPM 與能量變化，間隔 5 秒以上且同時間最多 1 條），進行期間該軌道不會重疊出現多餘拍子。
* **跟隨拍子變色的蓄力光環**：按住期間於判定線下方置中顯示隨拍子變色的圓形進度環（`0% → 100%`）與漸升蓄力音效，按滿尾端炸出全高度閃電與 28 顆粒子大爆裂（`HOLD +100`）。

### 5. 五段難度分級
| 難度 | 單軌冷卻 | 全域間隔 | 單幀上限 | 稀疏補拍上限 | 預設速度 | 備註 |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **簡單 Easy** | `0.34s` | `0.18s` | 1 顆 | `0.85s` | `420 px/s` | 適合新手熟悉節奏 |
| **標準 Normal** | `0.22s` | `0.11s` | 2 顆 | `0.55s` | `520 px/s` | 預設均衡體驗 |
| **困難 Hard** | `0.14s` | `0.075s` | 2 顆 | `0.36s` | `660 px/s` | 高速與密集突波判定 |
| **惡夢 Nightmare** | `0.10s` | `0.055s` | 3 顆 | `0.24s` | `720 px/s` | 高密度三鍵同時落鍵 |
| **地獄 Hell** | `0.08s` | `0.04s` | 4 顆 | `0.16s` | `780 px/s` | **限定 6 鍵模式遊玩** |

### 6. 10 種圖標化統一按鍵音效與獨立音量同步
* **10 種即時試聽音效**：支援全軌道統一音色，點擊圖標按鈕即可試聽並套用——木魚（`🎵`）、重低鼓（`🥁`）、街機鈴（`🔔`）、雷射（`⚡`）、拍手（`👏`）、機械青軸（`⌨️`）、8-Bit（`👾`）、銅鈸（`💿`）、拇指琴（`🎹`）、808 牛鈴（`🛎️`）。
* **雙軌獨立音量**：切換至「內建電音」或「本機音樂檔」時主音量自動設為 `40%`；切換至「瀏覽器分頁」時自動設為 `0%`。打擊音效開關與音量獨立輸出，不受主音量控制。
* **音訊預讀同步**：支援以 **100 ms** 為區隔進行 `-1000 ms`（提前）至 `+1000 ms`（延遲）微調。

### 7. 即時節奏表現分析、快捷控制與隱藏彩蛋
* **即時節奏表現分析**：顯示即時 **點擊速度（NPS）**、**連擊倍率（1.0x–3.0x）** 與近 20 拍 **平均打擊偏移（ms）** 游標條，方便對照微調延遲。
* **單鍵快捷控制**：遊戲中支援 **`Space`** 暫停／繼續、**`R`** 快速重開一局與 **切換全螢幕遊玩**。
* **震撼打擊特效與隱藏暗號**：擊中時觸發全高度霓虹閃電電弧、雙倍強化粒子爆裂、衝擊環、畫面微震與 Fever 邊框脈動（20+ / 50+ Combo），頂部支援社群分享（FB / Threads / IG / X / 複製連結），並內藏 `[ SECRET_PROTOCOL // KONAMI CODE ]` 彩蛋等待玩家發掘。

## 玩法說明

1. **選擇音樂來源**：在左側「1. 選擇音樂來源」挑選 **內建電音**、上傳 **本機音樂檔**，或點擊 **瀏覽器分頁** 並於彈窗中勾選「分享分頁音訊」。
2. **調整模式、配色與音效**：在左側挑選視覺主題，在右側設定 **4 鍵／6 鍵**、**全頻段／純人聲**、難度、是否開啟 **長按音符** 與試聽喜歡的按鍵音效。
3. **開始遊戲**：點擊 **▶ 開始遊戲**，當音符落到下方判定線時按下對應按鍵（`D F J K` 或 `S D F J K L`）或點擊下方軌道鍵。
4. **微調同步**：遊玩時可參考左側「平均打擊偏移」判斷自己偏早或偏晚，再調整右側的 `100 ms` 同步滑桿。

## 聲明與授權

* **遊戲框架構思**：`fREE2HK`
* **最後更新日期**：`2026/12/09`（`v0.37c0347`）
* 此遊戲呈現效果及 HTML 程式碼均由 AI 製作，純粹自娛並不能作為商業用途。
* 歡迎任何人自行修改、複製或發布此 HTML 遊戲，同時請保留原遊戲框架構思者名稱（`fREE2HK`）。