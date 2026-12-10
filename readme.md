# Pulse Anything Rhythm `v0.37d1832`

> **Anything Can Drive the Beat** —— A pure front-end, browser-audio-driven 4-key / 6-key rhythm game with real-time FFT spectrum analysis and live 6-band EQ.

[English](#features) | [繁體中文](#繁體中文說明)

* **Play Online**: <https://free2hk.github.io/>
* **GitHub Repository**: [https://github.com/fREE2HK/free2hk.github.io/tree/main](https://www.google.com/search?q=https://github.com/fREE2HK/free2hk.github.io/tree/main)
* **Author's AI Playlist (Google Flow Music)**: [🎵 Open Author’s AI Playlist](https://www.flowmusic.app/playlist/41bf0e7d-684d-4a15-a5af-f812aafd18da)
* **Sister Project**: [🎸 Try Guitar Anything Rhythm](https://www.google.com/search?q=https://free2hk.github.io/Guitar-Anything-Rhythm/)
* **Recommended Browsers**: Desktop **Google Chrome** or **Microsoft Edge** on Windows / macOS (full support for browser tab audio capture and low-latency Web Audio API)

---

## Features

### 1. Bilingual UI (`繁中 / EN`) & Four-Column Arcade Layout
* **Auto Language Detection & Toggle**: Automatically detects the visitor's browser language (`English` or `Traditional Chinese`) on load, with a one-click **`繁中 / EN`** toggle in the top bar.
* **Balanced 4-Column Desktop Workspace**:
  1. **Left**: Audio source selector, visual themes, live performance meter, quick shortcuts, and promo links (**Author's AI Playlist** & **Guitar Anything Rhythm**).
  2. **Center**: Track progress, hit stats, and a wide, **705px**-tall playfield with enlarged on-screen touch keys.
  3. **Center-Right**: **Live FFT Spectrum & Real-Time Band EQ** panel positioned right beside the playfield for zero-scroll monitoring.
  4. **Right**: Enlarged **Controls & Sync** panel featuring full-width Main Volume & Hit SFX sliders, 10 icon-based SFX presets, difficulty selector, and transport buttons.
* **4 Visual Themes**: Switch anytime between **Cyber Neon (賽博霓虹)**, **Inferno Gold (烈焰紅金)**, **Aurora Mint (極光翠綠)**, and **Sakura Pulse (櫻花粉紫)** — dynamically recoloring notes, lane beams, hold gauges, FFT spectrum bars, lane energy meters, and EQ sliders together.

### 2. Live FFT Spectrum & Real-Time EQ (`即時動態 FFT 頻譜`)
* **1024-Point Real-Time FFT Visualizer**: Streams live frequency energy from **all three audio sources** (Built-in Synth, Local Audio, and Browser Tab Capture) into a 42-bar spectrum canvas with floating peak-hold caps and a live dominant **Peak Hz** readout.
* **Adaptive Per-Lane Hz Guide**: Automatically updates to match your active **4-Key / 6-Key** and **Full Band / Vocal Only** mode, displaying each lane's exact Hz range, real-time energy `%` bar, and an instrument/vocal breakdown:
  * **Full Band (4-Key)**: `D` (`20–140 Hz` Kick & Sub-Bass) · `F` (`140–500 Hz` Snare & Groove) · `J` (`500–2000 Hz` Vocals & Melody) · `K` (`2000–7500 Hz` Hi-Hats & Synth Shimmer)
  * **Full Band (6-Key)**: `S` (`20–100 Hz` 808 Sub) · `D` (`100–250 Hz` Kick & Bass) · `F` (`250–650 Hz` Snare & Chords) · `J` (`650–1800 Hz` Vocals & Mid) · `K` (`1800–4200 Hz` Lead & Guitar) · `L` (`4200–8500 Hz` Cymbals & Air)
  * **Vocal Only (`300–3600 Hz`)**: Splits human vocal chest voice, lead fundamentals, chorus highs, and crisp consonants/air across 4 or 6 lanes.
* **Live 6-Band Web Audio EQ (`-12.0 dB` to `+12.0 dB`)**: Built with `BiquadFilterNode` (`lowshelf`, `peaking`, `highshelf`) routed **before** the FFT `AnalyserNode` and audio output. Boosting or cutting any Hz slider **shapes both your audio playback and real-time note spawn density** (double-click any slider to reset to `0.0 dB`).
* **One-Click EQ Presets**: Switch instantly between **`Flat`**, **`Bass+`**, **`Vocal+`**, and **`EDM`**, or hover the **`?`** icon beside the card title for an in-game summary.

### 3. Three Audio Sources — Play Anywhere
* **Built-in Synth Tracks (12 Original Tracks)**: Ready to play immediately with no file uploads or permissions required, featuring 12 synthesized electronic tracks from 92 to 160 BPM.
* **Local Audio Files**: Supports `MP3`, `WAV`, `OGG`, `M4A`, and more with real-time spectral energy analysis.
* **Browser Tab Audio Capture**: Open the **Author's AI Playlist** on Google Flow Music (or YouTube / Spotify Web) in another tab, click **Capture Browser Tab Audio** (`擷取瀏覽器分頁音訊`), check **"Share tab audio"**, and optionally customize the displayed title via **Set Name** (`設定曲名`).

### 4. Smart Spectral Detection (`v0.37` Adaptive Engine)
* **4-Key & 6-Key Modes**: Switch between **4-Key (`D` `F` `J` `K`)** and **6-Key (`S` `D` `F` `J` `K` `L`)**.
* **Full Band & Vocal Only (`300–3,600 Hz`)**: Choose full-band beat tracking or filter out bass kicks and cymbals to focus purely on vocal frequencies (hover `?` below each button for detailed frequency bands).
* **Adaptive & Balanced Charting**: Uses an **18-frame** moving average with a **2-second** dynamic floor (`0.45x–1.20x`), **Lane Balancing** (prevents single-lane repetition), **Global Min-Gap**, and **Sparse-Gap Fill** (prevents long silent stretches during sustained/compressed passages).

### 5. Optional Accent Hold Notes (Default: OFF)
* **Toggleable Gameplay**: Enable or disable **`⏳ Hold Notes`** anytime right beside the Start button (default `OFF`).
* **Dynamic Length & Clean Spacing**: Appears occasionally as a `0.38s–1.45s` accent synced to BPM or energy (5s+ cooldown, max 1 active hold at a time, and never overlaps extra tap notes on the same lane).
* **Lane-Colored Charge Gauge & Finish Burst**: Holding displays a lane-colored circular progress gauge (`0% → 100%`) centered below the judgment line with rising tick SFX, culminating in a full-height lightning and 28-particle burst (`HOLD +100`).

### 6. Five Difficulty Levels
| Difficulty | Lane Cooldown | Global Min-Gap | Max Notes / Frame | Sparse-Gap Fill | Default Speed | Notes |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **Easy** | `0.34s` | `0.18s` | 1 | `0.85s` | `420 px/s` | Great for learning |
| **Normal** | `0.22s` | `0.11s` | 2 | `0.55s` | `520 px/s` | Balanced default |
| **Hard** | `0.14s` | `0.075s` | 2 | `0.36s` | `660 px/s` | Fast & responsive |
| **Nightmare (惡夢)** | `0.10s` | `0.055s` | 3 | `0.24s` | `720 px/s` | High-density chords |
| **Hell (地獄)** | `0.08s` | `0.04s` | 4 | `0.16s` | `780 px/s` | **6-Key mode only** |

### 7. 10 Icon-Based Unified Hit SFX, Dual Volume & Quick Controls
* **10 Distinct Hit Sound Presets**: Woodblock (`🎵`), Kick (`🥁`), Bell (`🔔`), Laser (`⚡`), Clap (`👏`), Mech Switch (`⌨️`), 8-Bit Coin (`👾`), Hi-Hat (`💿`), Kalimba (`🎹`), and 808 Cowbell (`🛎️`).
* **Independent Dual Volume & Lookahead Sync**: Main Volume defaults to `40%` for Built-in Synth / Local Files and `0%` for Browser Tab Capture, paired with full-width sliders and **100 ms** step lookahead sync (`-1000 ms` to `+1000 ms`).
* **Live Performance Meter & Easter Egg**: Real-time **NPS**, **Combo Multiplier** (`1.0x–3.0x`), **Avg Timing Offset (ms)**, `Space` Pause/Resume, `R` Quick Restart, Fullscreen toggle, social sharing, and a hidden `[ SECRET_PROTOCOL // KONAMI CODE ]` Autoplay Easter egg.

## How to Play

1. **Choose an Audio Source**: Select **Built-in Synth**, upload a **Local Audio File**, or open the **Author's AI Playlist** in another tab and click **Capture Browser Tab Audio**.
2. **Customize Mode, Theme & EQ**: Pick **4-Key** or **6-Key**, **Full Band** or **Vocal Only**, choose a theme, difficulty, optional **Hold Notes**, and adjust the **Live EQ** sliders or presets (`Flat` / `Bass+` / `Vocal+` / `EDM`) as you play.
3. **Start Playing**: Click **▶ Start** (`▶ 開始遊戲`) and press `D F J K` / `S D F J K L` (or tap the on-screen keys) when notes reach the judgment line.
4. **Fine-Tune Timing**: Watch your **Avg Offset** on the left panel and adjust the **100 ms** sync slider if needed.

## Credits & License

* **Game Framework Concept**: `fREE2HK`
* **Last Updated**: `2026/12/10` (`v0.37d1832`)
* All visual effects and HTML/JS source code in this game were created by AI purely for personal entertainment and must not be used for commercial purposes.
* Anyone is welcome to modify, copy, or redistribute this HTML game, provided that the original game framework creator's name (`fREE2HK`) is retained.

---

# 繁體中文說明

> **萬物皆可擷取節奏** —— 一款純前端、由瀏覽器音訊即時驅動的 4 鍵／6 鍵音樂節奏遊戲，內建即時動態 FFT 頻譜分析與實時 6 段 EQ 調音。

* **線上遊玩**：<https://free2hk.github.io/>
* **GitHub 專案主頁**：[https://github.com/fREE2HK/free2hk.github.io/tree/main](https://www.google.com/search?q=https://github.com/fREE2HK/free2hk.github.io/tree/main)
* **作者精選 AI 歌單（Google Flow Music）**：[🎵 打開作者精選 AI 歌單](https://www.flowmusic.app/playlist/41bf0e7d-684d-4a15-a5af-f812aafd18da)
* **關聯姊妹作**：[🎸 試玩 Guitar Anything Rhythm](https://www.google.com/search?q=https://free2hk.github.io/Guitar-Anything-Rhythm/)
* **建議瀏覽器**：Windows / macOS 桌面版 **Google Chrome** 或 **Microsoft Edge**（完整支援分頁音訊擷取與低延遲 Web Audio API）

## 遊戲特點

### 1. 自動雙語介面（`繁中 / EN`）與四欄式街機排版
* **自動偵測瀏覽器語系**：頁面載入時會自動依玩家瀏覽器語言顯示繁體中文或全英文介面，並可隨時點擊頂部 **`繁中 / EN`** 按鈕一鍵切換。
* **四欄式寬敞桌面配置**：
  1. **最左側**：音樂來源、視覺主題、即時節奏表現分析、單鍵快捷控制，以及推廣傳送門（**作者精選 AI 歌單** 與 **Guitar Anything Rhythm**）。
  2. **中央遊玩區**：曲目時間進度、判定統計與寬敞加高的 `705px` 軌道區與觸控按鍵。
  3. **中右欄**：獨立成欄的 **即時動態 FFT 頻譜與實時 EQ 調音區**，遊玩時免捲動即可直接看圖並調音。
  4. **最右側**：加寬版 **2. 按鍵模式與同步設定**，包含滿寬主音量／音效滑桿、10 種打擊音效、難度選擇與開始／長按／停止按鈕。
* **四套視覺主題配色**：可隨時一鍵切換 **賽博霓虹**、**烈焰紅金**、**極光翠綠**、**櫻花粉紫**，軌道音符、光柱、蓄力光環，以及 **FFT 頻譜長條、各軌能量條與 EQ 推桿色彩**都會同步換色。

### 2. 即時動態 FFT 頻譜與實時 EQ 微調（`v0.37d1832` 重點功能）
* **1024 點即時 FFT 頻譜圖**：無論使用「內建電音」、「本機音樂檔」或「瀏覽器分頁擷取」，系統都會即時繪製 42 條彩色頻譜柱狀圖、頂部峰值回落點（Peak Cap），並於右上角顯示當前音樂的**主峰值頻率（峰值 Hz）**。
* **各軌道 Hz 頻段即時說明與能量條**：卡片下方會自動對應你選擇的 **4 鍵／6 鍵** 與 **全頻段／純人聲** 模式，逐一列出每個按鍵負責的 Hz 範圍、即時能量百分比（`%`）與聲音內容說明：
  * **全頻段（4 鍵）**：`D`（`20–140 Hz` 大鼓重擊與超低頻脈衝）· `F`（`140–500 Hz` 軍鼓主體與貝斯厚實度）· `J`（`500–2000 Hz` 主唱人聲與主旋律）· `K`（`2000–7500 Hz` 高音鈸與合成器泛音）
  * **全頻段（6 鍵）**：`S`（`20–100 Hz` 超重低音 808）· `D`（`100–250 Hz` 大鼓與主貝斯）· `F`（`250–650 Hz` 軍鼓與中低頻和弦）· `J`（`650–1800 Hz` 人聲主體）· `K`（`1800–4200 Hz` 電音 Lead 與吉他）· `L`（`4200–8500 Hz` 金屬鈸與空氣感）
  * **純人聲（`300–3600 Hz`）**：過濾大鼓與鈸聲，細分為低音人聲、主唱中頻、高音穿透與唇齒氣音等 4／6 軌頻段。
* **實時 6 段 Web Audio EQ（`-12.0 dB ～ +12.0 dB`）**：採用原生 `BiquadFilterNode`（`lowshelf` / `peaking` / `highshelf`）串接於 **FFT 偵測器與音訊輸出之前**（方案 1 連動架構）。拖動任一 Hz 推桿時，**不只能即時改變耳機聽感，還會同步調整該軌道的落鍵密度**；雙擊任意推桿即可快速歸零（`0.0 dB`）。
* **一鍵音效預設與懸浮說明**：提供 **`Flat`**（原音）、**`Bass+`**（重低音強化）、**`Vocal+`**（人聲突出）、**`EDM`**（派對高低頻強化）四組預設；滑鼠移至標題旁的 **`?`** 圖示即可查看完整說明。

### 3. 三種音樂來源，隨時開打
* **內建電音（12 首原創曲目）**：無需上傳檔案或任何權限，內建 92–160 BPM 多種電子風格合成曲目，開啟即可試玩。
* **本機音樂檔**：支援匯入 `MP3`、`WAV`、`OGG`、`M4A` 等常見音訊格式，系統會即時分析音訊頻譜能量並自動生成對應譜面。
* **瀏覽器分頁音訊擷取**：在「瀏覽器分頁」面板內可直接點擊 **「🎵 打開作者精選 AI 歌單」**（Google Flow Music 播放清單）於新分頁播放，再回到遊戲按下「擷取瀏覽器分頁音訊」並勾選「分享分頁音訊」即可開玩，並支援「設定曲名」自訂顯示歌名。

### 4. 智慧頻譜偵測引擎（`v0.37` 自適應演算法）
* **4 鍵／6 鍵雙模式**：支援 **4 鍵（`D` `F` `J` `K`）** 與 **6 鍵（`S` `D` `F` `J` `K` `L`）**。
* **全頻段（Full Band）與純人聲（Vocal Only）**：全頻段依鼓組與旋律分軌；純人聲則專注擷取 `300–3,600 Hz` 人聲旋律打拍子（滑鼠移至 `?` 下方即可查看完整參數）。
* **自適應平衡機制**：採用 **18 幀**移動平均與近 **2 秒**動態門檻縮放（`0.45x–1.20x`），搭配**軌道負載平衡**、**全域最短間隔**與**稀疏補拍保護**。

### 5. 可選點綴式「長按音符（Hold Notes）」（預設關閉）
* **自由開關**：可在「▶ 開始遊戲」旁點擊 **`⏳ 長按音符`** 隨時切換開關（預設關閉）。
* **動態長短與防重疊**：開啟後僅於強拍偶爾點綴出現（`0.38–1.45 秒`，間隔 5 秒以上且同時間最多 1 條），進行期間該軌道不會重疊出現多餘拍子。
* **跟隨拍子變色的蓄力光環**：按住期間於判定線下方置中顯示圓形進度環（`0% → 100%`）與漸升蓄力音效，按滿尾端炸出全高度閃電與 28 顆粒子大爆裂（`HOLD +100`）。

### 6. 五段難度分級
| 難度 | 單軌冷卻 | 全域間隔 | 單幀上限 | 稀疏補拍上限 | 預設速度 | 備註 |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **簡單 Easy** | `0.34s` | `0.18s` | 1 顆 | `0.85s` | `420 px/s` | 適合新手熟悉節奏 |
| **標準 Normal** | `0.22s` | `0.11s` | 2 顆 | `0.55s` | `520 px/s` | 預設均衡體驗 |
| **困難 Hard** | `0.14s` | `0.075s` | 2 顆 | `0.36s` | `660 px/s` | 高速與密集突波判定 |
| **惡夢 Nightmare** | `0.10s` | `0.055s` | 3 顆 | `0.24s` | `720 px/s` | 高密度三鍵同時落鍵 |
| **地獄 Hell** | `0.08s` | `0.04s` | 4 顆 | `0.16s` | `780 px/s` | **限定 6 鍵模式遊玩** |

### 7. 10 種圖標化統一按鍵音效、雙軌音量與快捷控制
* **10 種即時試聽音效**：木魚（`🎵`）、重低鼓（`🥁`）、街機鈴（`🔔`）、雷射（`⚡`）、拍手（`👏`）、機械青軸（`⌨️`）、8-Bit（`👾`）、銅鈸（`💿`）、拇指琴（`🎹`）、808 牛鈴（`🛎️`）。
* **滿寬雙軌獨立音量與預讀同步**：主音量於「內建電音／本機檔」自動設為 `40%`、「瀏覽器分頁」設為 `0%`，打擊音效獨立輸出不受主音量影響；支援 **100 ms** 步進預讀同步（`-1000 ms` 至 `+1000 ms`）。
* **即時表現分析與隱藏彩蛋**：顯示即時 **NPS**、**連擊倍率（1.0x–3.0x）** 與 **平均打擊偏移（ms）**，支援 `Space` 暫停、`R` 快速重開、全螢幕遊玩、社群分享與 `[ SECRET_PROTOCOL // KONAMI CODE ]` 隱藏彩蛋。

## 玩法說明

1. **選擇音樂來源**：在最左側挑選 **內建電音**、上傳 **本機音樂檔**，或切換至 **瀏覽器分頁** 點開「🎵 打開作者精選 AI 歌單」並勾選「分享分頁音訊」。
2. **調整模式、配色與 EQ**：挑選視覺主題，在右側設定 **4 鍵／6 鍵**、**全頻段／純人聲**、難度與按鍵音效，並可隨時在中右欄拖動各 Hz 的 **EQ 推桿**或切換 `Flat / Bass+ / Vocal+ / EDM`。
3. **開始遊戲**：點擊 **▶ 開始遊戲**，當音符落到下方判定線時按下對應按鍵（`D F J K` 或 `S D F J K L`）或點擊下方軌道鍵。
4. **微調同步**：遊玩時可參考左側「平均打擊偏移」判斷偏早或偏晚，再調整右側的 `100 ms` 同步滑桿。

## 聲明與授權

* **遊戲框架構思**：`fREE2HK`
* **最後更新日期**：`2026/12/10`（`v0.37d1832`）
* 此遊戲呈現效果及 HTML 程式碼均由 AI 製作，純粹自娛並不能作為商業用途。
* 歡迎任何人自行修改、複製或發布此 HTML 遊戲，同時請保留原遊戲框架構思者名稱（`fREE2HK`）。