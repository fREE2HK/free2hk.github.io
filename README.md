# Pulse Anything Rhythm `v0.6a0225`

> **Anything Can Drive the Beat** —— A pure front-end, browser-audio-driven 4-key / 6-key rhythm game featuring a toggleable **Dynamic Chart Design Layer (Sampling Beta)**, Spatial 3D highway view, toggleable Neon Boss Raid mode, real-time FFT spectrum analysis, live 6-band EQ, oscilloscope backdrop, and end-of-track offset diagnostics.

[English](https://www.google.com/search?q=%23features) | [繁體中文](https://www.google.com/search?q=%23%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%E8%AA%AA%E6%98%8E)

* **Play Online**: [https://free2hk.github.io/](https://www.google.com/search?q=https%3A%2F%2Ffree2hk.github.io%2F)

* **GitHub Repository**: [https://github.com/fREE2HK/free2hk.github.io/tree/main](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2FfREE2HK%2Ffree2hk.github.io%2Ftree%2Fmain)

* **Author's AI Playlist (Google Flow Music)**: [🎵 Open Author’s AI Playlist](https://www.google.com/search?q=https%3A%2F%2Fwww.flowmusic.app%2Fplaylist%2F41bf0e7d-684d-4a15-a5af-f812aafd18da)

* **Sister Project**: [🎸 Try Guitar Anything Rhythm](https://www.google.com/search?q=https%3A%2F%2Ffree2hk.github.io%2FGuitar-Anything-Rhythm%2F)

* **Recommended Browsers**: Desktop **Google Chrome** or **Microsoft Edge** on Windows / macOS (full support for browser tab audio capture and low-latency Web Audio API)

## Features

### 1. Bilingual UI (`繁中 / EN`), 4-Column Arcade Layout & Focus Mode

* **Auto Language Detection & Toggle**: Automatically detects the visitor's browser language (`English` or `Traditional Chinese`) on load, with a one-click **`繁中 / EN`** toggle in the top bar.

* **Balanced 4-Column Desktop Workspace**:

  1. **Left**: Audio source selector, visual themes, **Playfield View (`Classic 2D` / `Spatial`)**, **⚔️ Boss Raid** toggle, live performance meter, quick shortcuts (**Fullscreen**, **Focus Mode**, **Reduced Motion**), and promo links (**Author's AI Playlist** & **Guitar Anything Rhythm**).

  2. **Center**: Track progress, hit stats, wide **705px**-tall playfield with on-screen touch keys, and the **Boss Energy & `⚡ Fire Beam (Shift)`** bar when Boss Raid is active.

  3. **Center-Right**: **Live FFT Spectrum & Real-Time Band EQ** panel positioned right beside the playfield for zero-scroll monitoring.

  4. **Right**: Enlarged **Controls & Sync** panel featuring full-width Main Volume & Hit SFX sliders, 10 icon-based SFX presets, 4-beat tap calibration, difficulty selector, the **🎛️ Chart Design Layer** toggle (`✨ On (Dynamic)` / `🎚️ Classic (v0.4)`), and transport buttons.

* **Focus Mode (`🎬 Focus Mode`)**: Collapses sidebars, header, and footer into a distraction-free centered playfield (`Esc` or top-right button to exit anytime).

* **4 Visual Themes**: Switch anytime between **Cyber Neon (賽博霓虹)**, **Inferno Gold (烈焰紅金)**, **Aurora Mint (極光翠綠)**, and **Sakura Pulse (櫻花粉紫)** — dynamically recoloring notes, lane beams, hold gauges, FFT spectrum bars, lane energy meters, and custom CSS `--eq-color` EQ sliders together.

### 2. Dual Playfield Views (`Classic 2D` / `Spatial`) & Visual Immersion

* **Playfield View Switcher (Default: `Classic 2D`)**: Switch live between **Classic 2D** and **Spatial** perspective highway (saved to `localStorage`):

  * **Balanced Readability Angle**: Uses a smooth `C1`-continuous perspective curve and a `46%` horizon width so high-BPM tracks and 6-Key (`S D F J K L`) chords stay crisp and readable without extreme visual acceleration.

  * **3D Highway Visuals**: Features a moving perspective beat grid, beveled 3D notes, trapezoidal hold ribbons, interactive 3D mechanical keycaps that depress on hit, perspective-aligned lightning bolts & hit rings, and flanking side-wing spectrum bars.

* **FEVER (`25+ Combo`) & OVERDRIVE (`50+ Combo`)**: Activates hyperspace starfield streaks, pulsing neon side-rail energy beams, glowing edge auras, and a top playfield status badge.

* **Bass-Reactive Time-Domain Oscilloscope**: Uses real-time `AnalyserNode.getByteTimeDomainData` across all audio sources to draw a live waveform above the playfield, paired with a bass-pulsing judgment line.

* **Reduced Motion Toggle (`無障礙減動態`)**: Respects `prefers-reduced-motion` and saves preferences to `localStorage`, disabling screen shake, lightning arcs, and hyperspace flashes while keeping note readability crisp.

### 3. ⚔️ Boss Raid Mode (`⚔️ Boss 討伐`)

An optional, toggleable arcade battle mode (Default: **OFF**, saved to `localStorage`) that turns your Combo into an active laser attack — compatible with both **Classic 2D** and **Spatial** views:

* **Non-Intrusive Floating Cyber Boss**: Spawns an evolving geometric holographic Boss (`LV.1`, `LV.2`, `LV.3` tiers with scaling HP) and HP bar at the top horizon. In **Spatial** mode, the highway automatically reserves upper sky space so the Boss never overlaps falling notes.

* **Normal Attacks & Combo Beam Charging**:

  * Every judged note deals chip damage and charges the **Beam Energy Bar (`0% → 100%`)**: `PERFECT` (`35` dmg, `+4%`), `GOOD` (`20` dmg, `+3%`), `OK` (`10` dmg, `+2%`), Hold ticks (`8` dmg, `+1%`), and Hold finishes (`50` dmg, `+5%`).

  * Reaching any **25x Combo** milestone (`25`, `50`, `75`...) immediately tops up the energy bar to **100% (`⚡ BEAM READY — PRESS [SHIFT]`)**.

* **Curved Bottom-to-Top Laser Barrage (`Shift`)**: Press **`Shift`** (or click **`⚡ Fire Beam (Shift)`** below the keys) to fire **4 or 6 simultaneous randomized Bezier-curved plasma beams** from the judgment keycaps upward into the Boss, triggering a synthesized Web Audio laser sweep, impact shockwaves, and massive burst damage (`450 + min(350, Combo × 4)`). (In Autoplay mode, beams fire automatically when charged.)

* **Boss Defeat Rewards & Result Tracking**: Defeating a Boss awards **`⚔️ BOSS DEFEATED +5000`** bonus score, triggers burst particles and victory synth chimes, and materializes the next-tier Boss. At the end of the track, the Result Card displays **`⚔️ Boss Raid: Final LV.X (Y Defeated)`**.

### 4. Live FFT Spectrum & Real-Time 6-Band EQ (`即時動態 FFT 頻譜`)

* **1024-Point Real-Time FFT Visualizer**: Streams live frequency energy from **all three audio sources** (including **Built-in Synth**, Local Audio, and Browser Tab Capture) into a 42-bar spectrum canvas with floating peak-hold caps and a live dominant **Peak Hz** readout.

* **Adaptive Per-Lane Hz Guide**: Automatically updates to match your active **4-Key / 6-Key** and **Full Band / Vocal Only** mode, displaying each lane's exact Hz range, real-time energy `%` bar, and an instrument/vocal breakdown:

  * **Full Band (4-Key)**: `D` (`20–140 Hz` Kick & Sub-Bass) · `F` (`140–500 Hz` Snare & Groove) · `J` (`500–2000 Hz` Vocals & Melody) · `K` (`2000–7500 Hz` Hi-Hats & Synth Shimmer)

  * **Full Band (6-Key)**: `S` (`20–100 Hz` 808 Sub) · `D` (`100–250 Hz` Kick & Bass) · `F` (`250–650 Hz` Snare & Chords) · `J` (`650–1800 Hz` Vocals & Mid) · `K` (`1800–4200 Hz` Lead & Guitar) · `L` (`4200–8500 Hz` Cymbals & Air)

  * **Vocal Only (`300–3600 Hz`)**: Splits human vocal chest voice, lead fundamentals, chorus highs, and crisp consonants/air across 4 or 6 lanes.

* **Live 6-Band Web Audio EQ (`-12.0 dB` to `+12.0 dB`)**: Built with `BiquadFilterNode` (`lowshelf`, `peaking`, `highshelf`) routed **before** the FFT `AnalyserNode` and audio output. Boosting or cutting any Hz slider **shapes both your audio playback and real-time note spawn density** across all sources (double-click any slider to reset to `0.0 dB`).

* **One-Click Presets + Persistent `Custom` Slot**: Switch between **`Flat`**, **`Bass+`**, **`Vocal+`**, **`EDM`**, and **`Custom`** (automatically saves your 4-Key and 6-Key EQ curves to `localStorage`).

### 5. End-of-Track Result Card, Offset Histogram & 4-Beat Tap Calibration

* **Result Card & Early/Late Histogram**: Displays Grade (**`S+` / `S` / `A` / `B` / `C`**), Score, Max Combo, Accuracy, judgment counts, final **Boss Raid Level & Defeats** (when Boss mode is active), a Canvas-drawn **Early/Late Offset Distribution Histogram** (`-180ms` to `+180ms`), an actionable Lookahead adjustment tip, and **`localStorage` Personal Best (`NEW BEST!`)** tracking.

  * **Built-in Synth & Local Audio**: Stops spawning new notes at track end, lets remaining notes finish falling, and waits **1 second** after the final note clears before showing the Result Card.

  * **Browser Tab Mode**: The stop button switches to **`⏹ Stop / Finish`** (`⏹ 停止/結算`) and opens the Result Card whenever **5 or more total notes** were judged.

* **4-Beat Tap-to-Calibrate Wizard (`🎯 Calibrate`)**: Plays a steady Web Audio metronome click; tap the pad or press `Space` (`≥ 4` taps) to measure hardware/Bluetooth latency and apply it directly to the **10 ms**-step Lookahead Sync slider (`-1000 ms` to `+1000 ms`).

### 6. Three Audio Sources, Spectral Engine, Difficulties & SFX

* **Built-in Synth (12 Tracks)**, **Local Audio (`MP3 / WAV / OGG / M4A`)**, and **Browser Tab Audio Capture** (pairs seamlessly with **Author's AI Playlist** on Google Flow Music or YouTube / Spotify Web, with **Set Name** customization).

* **Smart Spectral Detection**: **18-frame** moving average with a **2-second** dynamic floor (`0.45x–1.20x`), **Lane Balancing**, **Global Min-Gap**, and **Sparse-Gap Fill** across **4-Key (`D F J K`)** and **6-Key (`S D F J K L`)**, in **Full Band** or **Vocal Only (`300–3,600 Hz`)** modes.

* **Optional Hold Notes (Default: OFF)**: Toggle **`⏳ Hold Notes`** beside Start for `0.38s–1.45s` accented holds with a lane-colored circular charge gauge (`0% → 100%`) and `HOLD +100` finish burst.

| Difficulty | Lane Cooldown | Global Min-Gap | Max Notes / Frame | Sparse-Gap Fill | Default Speed | Notes | 
| ----- | ----- | ----- | ----- | ----- | ----- | ----- | 
| **Easy** | `0.34s` | `0.18s` | 1 | `0.85s` | `420 px/s` | Great for learning | 
| **Normal** | `0.22s` | `0.11s` | 2 | `0.55s` | `520 px/s` | Balanced default | 
| **Hard** | `0.14s` | `0.075s` | 2 | `0.36s` | `660 px/s` | Fast & responsive | 
| **Nightmare (惡夢)** | `0.10s` | `0.055s` | 3 | `0.24s` | `720 px/s` | High-density chords | 
| **Hell (地獄)** | `0.08s` | `0.04s` | 4 | `0.16s` | `780 px/s` | **6-Key mode only** | 

* **10 Hit SFX Presets**: Woodblock (`🎵`), Kick (`🥁`), Bell (`🔔`), Laser (`⚡`), Clap (`👏`), Mech Switch (`⌨️`), 8-Bit Coin (`👾`), Hi-Hat (`💿`), Kalimba (`🎹`), and 808 Cowbell (`🛎️`), paired with independent Main Volume (`40%` Synth/File, `0%` Browser Tab) and SFX Volume sliders.

* **Shortcuts & Easter Egg**: `Shift` Fire Boss Beam, `Space` Pause/Resume, `R` Quick Restart, `Esc` Exit Focus Mode, and `[ SECRET_PROTOCOL // KONAMI CODE ]` (`↑ ↑ ↓ ↓ ← → ← → B A`) Autoplay Mode.

### 7. 🎛️ Dynamic Chart Design Layer (`Sampling Beta`)

Added in `v0.5a0117` and tuned in **`v0.6a0225`** as a toggleable design layer above the base spectral detector (leaving core hit judgment and 1024-pt FFT sampling untouched). Applies to **Local Audio** and **Browser Tab Audio** modes (Built-in Synth keeps its fixed-BPM sequencer):

* **Two-Row Toggle, `Sampling Beta` Badge & Hover Guide**: Located right above the transport buttons (`localStorage` key `pulse_chart_design_v1`, default **`Classic (v0.4)`**). Switch live between **`✨ On (Dynamic)`** and **`🎚️ Classic (v0.4)`** to compare pacing anytime, with a **`?`** hover tooltip and live phase badge (`Low Energy`, `Dynamic`, `Peak`, `Cooldown`, or `Classic`).

* **12-Second Intensity Curve (Verse vs. Chorus Pacing)**: Samples long-window energy every `0.10s` (`120` samples = `12s`) and compares the `2s` short window against it:

  * **Intro / Verse (`ratio < 0.88`)**: Raises onset threshold (`1.28x`) and min-gap (`1.22x`) for calmer breathing room.

  * **Peak (`ratio > 1.24`)**: Gently lowers threshold (`0.95x`, safety floor `0.90x`), keeps min-gap (`1.00x`), and enforces a `0.85s` double-note cooldown to prevent note spam.

  * Smoothly interpolates transitions (`alpha = 0.08`) to avoid jarring density jumps.

* **Energy-Gated Breather Windows**: After **`26+` notes** and **`11.0s`** since the last rest, waits for a natural energy valley (`< 0.94x` global average, or forced at **`42` notes**) to pause spawning briefly (`0.55s` Easy, `0.45s` Normal, `0.38s` Hard, `0.30s` Nightmare, `0.24s` Hell).

* **Difficulty Layering & Hold Gate**: Enforces single-note caps in `Easy` and `Normal` Verse sections while scaling double-note thresholds and pattern variety in higher tiers. **Hold Notes remain strictly controlled by the `⏳ Hold Notes` toggle (default OFF)**—when enabled, hold probability scales up in Chorus (`1.45x`) and down in Verse (`0.55x`).

## How to Play

1. **Choose an Audio Source**: Select **Built-in Synth**, upload a **Local Audio File**, or open the **Author's AI Playlist** in another tab and click **Capture Browser Tab Audio**.

2. **Customize View & Modes**: Pick **Classic 2D** or **Spatial** view, optionally enable **⚔️ Boss Raid**, select **4-Key** or **6-Key**, **Full Band** or **Vocal Only**, theme, difficulty, **Chart Design Layer (`On` / `Classic`)**, **Focus Mode**, and **Live EQ**.

3. **Start Playing**: Click **▶ Start** (`▶ 開始遊戲`) and press `D F J K` / `S D F J K L` (or tap the on-screen keys) when notes reach the judgment line. In Boss Raid mode, press **`Shift`** when the beam bar reaches `100%`!

4. **Review Results**: Check your Grade (`S+`–`C`), Boss Raid final level, and **Early/Late Offset Histogram** at the end of the track (or click **⏹ Stop / Finish** in Browser Tab mode after 5+ hits).

## Credits & License

* **Game Framework Concept**: `fREE2HK`

* **Last Updated**: `2026/12/23` (`v0.6a0225`)

* **License**: [LICENSE](https://github.com/fREE2HK/free2hk.github.io/blob/main/LICENSE) (Noncommercial use only)

* All visual effects and HTML/JS source code in this game were created by AI purely for personal entertainment and must not be used for commercial purposes.

* Anyone is welcome to modify, copy, or redistribute this HTML game, provided that the original game framework creator's name (`fREE2HK`) is retained.

# 繁體中文說明

> **萬物皆可擷取節奏** —— 一款純前端、由瀏覽器音訊即時驅動的 4 鍵／6 鍵音樂節奏遊戲，內建可切換式 **「🎛️ 動態譜面設計層（測試取樣中）」**、支援「經典 2D／空間軌道」雙視角、可選「⚔️ Boss 討伐」光束戰鬥模式、即時動態 FFT 頻譜分析、實時 6 段 EQ 調音與結算偏差診斷。

* **線上遊玩**：[https://free2hk.github.io/](https://www.google.com/search?q=https%3A%2F%2Ffree2hk.github.io%2F)

* **GitHub 專案主頁**：[https://github.com/fREE2HK/free2hk.github.io/tree/main](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2FfREE2HK%2Ffree2hk.github.io%2Ftree%2Fmain)

* **作者精選 AI 歌單（Google Flow Music）**：[🎵 打開作者精選 AI 歌單](https://www.google.com/search?q=https%3A%2F%2Fwww.flowmusic.app%2Fplaylist%2F41bf0e7d-684d-4a15-a5af-f812aafd18da)

* **關聯姊妹作**：[🎸 試玩 Guitar Anything Rhythm](https://www.google.com/search?q=https%3A%2F%2Ffree2hk.github.io%2FGuitar-Anything-Rhythm%2F)

* **建議瀏覽器**：Windows / macOS 桌面版 **Google Chrome** 或 **Microsoft Edge**（完整支援分頁音訊擷取與低延遲 Web Audio API）

## 遊戲特點

### 1. 自動雙語介面（`繁中 / EN`）、四欄街機排版與專注模式

* **自動偵測瀏覽器語系**：頁面載入時會自動依玩家瀏覽器語言顯示繁體中文或全英文介面，並可隨時點擊頂部 **`繁中 / EN`** 按鈕一鍵切換。

* **四欄式寬敞桌面配置**：

  1. **最左側**：音樂來源、視覺主題、**軌道視角（經典 2D／空間軌道）**、**⚔️ Boss 討伐開關**、即時節奏表現分析、單鍵快捷控制（含**全螢幕**、**🎬 專注模式**與**無障礙減動態**），以及推廣傳送門（**作者精選 AI 歌單** 與 **Guitar Anything Rhythm**）。

  2. **中央遊玩區**：曲目時間進度、判定統計、寬敞加高的 `705px` 軌道區與觸控按鍵，以及開啟 Boss 模式時顯示的 **光束能量槽與 `⚡ 光束砲 (Shift)` 按鈕**。

  3. **中右欄**：獨立成欄的 **即時動態 FFT 頻譜與實時 EQ 調音區**，遊玩時免捲動即可直接看圖並調音。

  4. **最右側**：加寬版 **2. 按鍵模式與同步設定**，包含滿寬主音量／音效滑桿、10 種打擊音效、4 拍延遲校準、難度選擇、🎛️ 譜面設計層（`✨ 開啟（動態譜面）`／`🎚️ 經典（v0.4 原版）`）與開始／長按／停止按鈕。

* **專注影院模式（`🎬 專注模式`）**：一鍵隱藏頁首、頁尾與左右控制欄，僅保留置中寬敞的遊玩軌道；按 `Esc` 或右上角按鈕即可隨時退出。

* **四套視覺主題配色**：可隨時一鍵切換 **賽博霓虹**、**烈焰紅金**、**極光翠綠**、**櫻花粉紫**，軌道音符、光柱、蓄力光環，以及 **FFT 頻譜長條、各軌能量條與自訂 `--eq-color` 樣式 EQ 推桿**都會精準同步換色。

### 2. 雙軌道視角（經典 2D／空間軌道）與視覺沉浸感

* **軌道視角切換（預設：經典 2D）**：可隨時於左側切換 **經典 2D** 與 **空間軌道**（偏好自動儲存於 `localStorage`）：

  * **讀譜平衡透視角**：採用平滑 `C1` 漸進透視曲線與 46% 遠端寬度，即使在 150+ BPM 高速曲目或 6 鍵（`S D F J K L`）譜面下仍能維持清晰讀譜，不會有極端視覺加速。

  * **空間軌道立體視覺**：具備隨節奏前進的透視地格、立體斜角音符、梯形長按光帶、按下會微幅下沉發光的 3D 機械鍵帽、沿軌道透視方向延伸的擊打閃電，以及移至軌道兩側的對稱頻譜條。

* **FEVER（25+ 連擊）／OVERDRIVE（50+ 連擊）覺醒狀態**：連擊達標時點亮軌道兩側流動霓虹光束、加速星際光流粒子與外框脈衝光暈，並於遊玩區頂部顯示狀態徽章。

* **重低音脈衝背景示波器**：透過即時 `AnalyserNode.getByteTimeDomainData`（全音樂來源統一擷取）於軌道上方繪製半透明即時波形，並讓判定線隨重低音呼吸發光。

* **無障礙減動態切換（`無障礙減動態`）**：支援 `prefers-reduced-motion` 自動偵測並儲存於 `localStorage`，開啟後會關閉畫面震動、閃電特效與劇烈閃光，保留乾淨俐落的落鍵體驗。

### 3. ⚔️ Boss 討伐模式（選配開關）

預設為 **關閉**（維持純粹音遊體驗），可隨時於左側「⚔️ Boss 討伐」切換為 **⚔️ 開啟**，支援 **經典 2D** 與 **空間軌道** 雙視角：

* **頂端浮空賽博 Boss（不遮擋音符）**：開啟後於軌道頂端中央浮現可進化的幾何線條霓虹 Boss 與血條（隨等級切換菱形核心、六角稜鏡、星芒多面體等三階外觀與遞增血量）。在 **空間軌道** 模式下，軌道遠端會自動預留上方空域，確保 Boss 與血條完全不干擾落鍵視線。

* **音符普攻與 Combo 光束蓄力**：

  * 每次擊中音符皆會對 Boss 造成普攻傷害並累積底部能量槽：`PERFECT`（`35` 傷害 / `+4%`）、`GOOD`（`20` 傷害 / `+3%`）、`OK`（`10` 傷害 / `+2%`）、長按蓄力跳動（`8` 傷害 / `+1%`）與長按完成（`50` 傷害 / `+5%`）。

  * 連擊每達 **25 的倍數 Combo**（25、50、75...）能量槽會立即充飽至 **100%**，畫面與按鈕同步亮起 **`⚡ BEAM READY — PRESS [SHIFT]`** 提示。

* **`Shift` 隨機曲線光束砲齊射**：按下鍵盤 **`Shift`**（或點擊按鍵區下方的 **⚡ 光束砲 (Shift)** 按鈕；使用 `Shift` 避開瀏覽器 `Ctrl+D/F/J/K/S/L` 快捷鍵衝突），4 條或 6 條軌道會同步從判定鍵帽**由下而上**射出帶隨機貝茲弧線的高能電漿光束轟擊 Boss，搭配專屬合成雷射音效、命中擴散衝擊波與高額爆發傷害（`450 + min(350, Combo × 4)`）。（在自動遊玩模式下蓄滿亦會自動發射。）

* **擊破獎勵與結算戰績**：將 Boss 血量歸零會觸發 **`⚔️ BOSS DEFEATED +5000`** 額外加分、粒子爆裂與勝利音效，並立即生成下一階更強的 Boss；曲目結束後的結算成績卡也會完整紀錄並顯示 **⚔️ BOSS 討伐戰績（最終等級 LV.X 與總擊破隻數）**。

### 4. 即時動態 FFT 頻譜與實時 6 段 EQ 微調

* **1024 點即時 FFT 頻譜圖**：無論使用 **內建電音**、本機音樂檔或瀏覽器分頁擷取，系統皆統一透過即時 `AnalyserNode` 繪製 42 條彩色頻譜柱狀圖、頂部峰值回落點（Peak Cap），並於右上角顯示當前音樂的**主峰值頻率（峰值 Hz）**。

* **各軌道 Hz 頻段即時說明與能量條**：卡片下方會自動對應你選擇的 **4 鍵／6 鍵** 與 **全頻段／純人聲** 模式，逐一列出每個按鍵負責的 Hz 範圍、即時能量百分比（`%`）與聲音內容說明：

  * **全頻段（4 鍵）**：`D`（`20–140 Hz` 大鼓重擊與超低頻脈衝）· `F`（`140–500 Hz` 軍鼓主體與貝斯厚實度）· `J`（`500–2000 Hz` 主唱人聲與主旋律）· `K`（`2000–7500 Hz` 高音鈸與合成器泛音）

  * **全頻段（6 鍵）**：`S`（`20–100 Hz` 超重低音 808）· `D`（`100–250 Hz` 大鼓與主貝斯）· `F`（`250–650 Hz` 軍鼓與中低頻和弦）· `J`（`650–1800 Hz` 人聲主體）· `K`（`1800–4200 Hz` 電音 Lead 與吉他）· `L`（`4200–8500 Hz` 金屬鈸與空氣感）

  * **純人聲（`300–3600 Hz`）**：過濾大鼓與鈸聲，細分為低音人聲、主唱中頻、高音穿透與唇齒氣音等 4／6 軌頻段。

* **實時 6 段 Web Audio EQ（`-12.0 dB ～ +12.0 dB`）**：採用原生 `BiquadFilterNode`（`lowshelf` / `peaking` / `highshelf`）串接於 **FFT 偵測器與音訊輸出之前**。拖動任一 Hz 推桿時，**不只能即時改變耳機聽感，還會同步調整該軌道的落鍵密度與 FFT 跳動**；雙擊任意推桿即可快速歸零（`0.0 dB`）。

* **一鍵預設與「自訂」記憶**：提供 **`Flat`**、**`Bass+`**、**`Vocal+`**、**`EDM`** 與 **`自訂`** 五組選項；拖動任何推桿皆會自動將 4 鍵／6 鍵曲線儲存至 `localStorage`，下次開啟自動還原。

### 5. 結算成績卡、偏差分佈直方圖與 4 拍聽聲校準

* **曲目結算成績卡與 Early/Late 直方圖**：顯示 **S+ / S / A / B / C** 評級、分數、最大連擊、準確率、四項判定統計、**Boss 最終等級與擊破數**（開啟 Boss 模式時顯示）、純 Canvas 繪製的 **打擊偏差分佈直方圖（`-180ms ～ +180ms`）**、Lookahead 同步微調建議，以及依曲目／鍵數／難度寫入 `localStorage` 的個人最佳紀錄（`NEW BEST!`）。

  * **內建電音／本機音樂檔**：曲目結束時停止生成新音符，待軌道上最後一顆音符完成擊打或落出後，延遲 **1 秒** 彈出結算卡。

  * **瀏覽器分頁模式**：停止按鈕會自動切換為 **「⏹ 停止/結算」**；只要該局總擊打數 **≥ 5 顆**，點擊停止/結算即會彈出該分頁曲目的結算成績卡。

* **4 拍聽聲延遲校準精靈（`🎯 4拍校準`）**：內建節拍器提示音，跟著節拍點擊按鈕或按 `Space`（至少 4 次），自動換算平均延遲並一鍵套用至 **10 ms** 細微步進的預讀同步滑桿（`-1000 ms` 至 `+1000 ms`）。

### 6. 三種音樂來源、五段難度分級與 10 種統一按鍵音效

* **內建電音（12 首原創曲目）**、本機音樂檔（`MP3 / WAV / OGG / M4A`）與 **瀏覽器分頁音訊擷取**（可於面板內直接開啟 **Google Flow Music 作者精選 AI 歌單**，並支援「設定曲名」自訂顯示名稱）。

* **自適應頻譜偵測**：採用 **18 幀**移動平均與近 **2 秒**動態門檻縮放（`0.45x–1.20x`），搭配軌道負載平衡、全域最短間隔與稀疏補拍保護，完整支援 **4 鍵（`D F J K`）** 與 **6 鍵（`S D F J K L`）** 的全頻段／純人聲模式。

* **可選點綴式「長按音符（Hold Notes）」（預設關閉）**：按住期間於判定線下方顯示圓形蓄力進度環（`0% → 100%`）與漸升音效，按滿尾端觸發全高度閃電與 28 顆粒子爆裂（`HOLD +100`）。

| 難度 | 單軌冷卻 | 全域間隔 | 單幀上限 | 稀疏補拍上限 | 預設速度 | 備註 | 
| ----- | ----- | ----- | ----- | ----- | ----- | ----- | 
| **簡單 Easy** | `0.34s` | `0.18s` | 1 顆 | `0.85s` | `420 px/s` | 適合新手熟悉節奏 | 
| **標準 Normal** | `0.22s` | `0.11s` | 2 顆 | `0.55s` | `520 px/s` | 預設均衡體驗 | 
| **困難 Hard** | `0.14s` | `0.075s` | 2 顆 | `0.36s` | `660 px/s` | 高速與密集突波判定 | 
| **惡夢 Nightmare** | `0.10s` | `0.055s` | 3 顆 | `0.24s` | `720 px/s` | 高密度三鍵同時落鍵 | 
| **地獄 Hell** | `0.08s` | `0.04s` | 4 顆 | `0.16s` | `780 px/s` | **限定 6 鍵模式遊玩** | 

* **10 種即時試聽音效**：木魚（`🎵`）、重低鼓（`🥁`）、街機鈴（`🔔`）、雷射（`⚡`）、拍手（`👏`）、機械青軸（`⌨️`）、8-Bit（`👾`）、銅鈸（`💿`）、拇指琴（`🎹`）、808 牛鈴（`🛎️`），搭配獨立雙軌音量控制。

* **快捷鍵與彩蛋**：`Shift` 發射 Boss 光束砲、`Space` 暫停／繼續、`R` 快速重開、`Esc` 退出專注模式，以及 `[ SECRET_PROTOCOL // KONAMI CODE ]`（`↑ ↑ ↓ ↓ ← → ← → B A`）自動遊玩彩蛋。

### 7. 🎛️ 動態譜面設計層（測試取樣中）

於 `v0.5a0117` 新增並在 **`v0.6a0225`** 調校的可切換設計層，在不改動核心打擊判定（`judgeLane`）與 1024 點 FFT 採樣的前提下，讓即時生成的譜面更具歌曲段落起伏與呼吸感（主要套用於 **本機音檔** 與 **瀏覽器分頁音訊**；內建電音仍維持固定 BPM 序列器）：

* **兩列式大型切換鍵、`測試取樣中` 標示與 `?` 懸浮說明**：位於右側開始鍵上方（偏好儲存於 `localStorage` 的 `pulse_chart_design_v1`，預設為 **`經典（v0.4 原版）`**）。可隨時在 **`✨ 開啟（動態譜面）`** 與 **`🎚️ 經典（v0.4 原版）`** 之間即時切換對比體感；標題旁設有琥珀色 **`測試取樣中`** 標籤與 **`?`** 說明卡，右側徽章亦會同步顯示當前音樂段落（`取樣緩衝`、`動態段落`、`峰值觸發`、`間隔冷卻`、`經典原版`）。

* **12 秒強度曲線（自動區分主歌與副歌）**：每 `0.10s` 取樣一筆長窗口能量（最多 `120` 筆、約 `12 秒`），與既有 `2 秒` 短窗口均線比對：

  * **前奏／主歌（能量比 `< 0.88`）**：適度提高觸發門檻（`1.28x`）並拉開最小間隔（`1.22x`），營造鋪陳空間。

  * **峰值觸發（能量比 `> 1.24`）**：溫和放寬門檻（`0.95x`、安全下限 `0.90x`），維持原本最小拍距（`1.00x`），並加入 `0.85s` 副軌補雙押冷卻，保留起伏同時防止爆譜。

  * 透過平滑過渡係數（`0.08`）逐幀漸變，避免密度突然跳躍。

* **能量閘控呼吸休止（Energy-Gated Breather）**：累積滿 **`26` 顆音符** 且距上次休止已過 **`11.0 秒`** 後，系統會偵測下一個自然能量谷值（低於全域平均 `0.94` 倍，或累積達 **`42` 顆音符** 時強制觸發），短暫暫停生成音符讓玩家喘息（休止時長依難度遞減：`Easy 0.55s`、`Normal 0.45s`、`Hard 0.38s`、`Nightmare 0.30s`、`Hell 0.24s`）。

* **難度分層與花樣變化**：依難度調整密度偏向、雙押門檻係數與花樣變化，並強制 `Easy` 全程與 `Normal` 主歌段落維持單押手感。**長按音符權限仍完全受 `⏳ 長按音符` 開關控制（預設關閉）**；開啟後會在副歌提高出現比重（`1.45x`）、主歌降低比重（`0.55x`）。

## 玩法說明

1. **選擇音樂來源**：在最左側挑選 **內建電音**、上傳 **本機音樂檔**，或切換至 **瀏覽器分頁** 點開「🎵 打開作者精選 AI 歌單」並勾選「分享分頁音訊」。

2. **切換視角與模式**：可於左側挑選 **經典 2D／空間軌道**，並依喜好開啟 **⚔️ Boss 討伐**、調整 **4 鍵／6 鍵**、**全頻段／純人聲**、難度、**🎛️ 譜面設計層（動態譜面／經典原版）**、**專注模式**與各 Hz 的 **EQ 推桿**。

3. **開始遊戲**：點擊 **▶ 開始遊戲**，當音符落到下方判定線時按下對應按鍵（`D F J K` 或 `S D F J K L`）或點擊下方軌道鍵；開啟 Boss 模式時，待能量槽滿 `100%` 按下 **`Shift`** 即可發射光束砲！

4. **檢視結算與偏差**：曲目結束後（或於瀏覽器分頁模式擊打 5 顆以上按 **⏹ 停止/結算**）即可查看評級、Boss 最終等級、個人最佳紀錄與 Early/Late 偏差直方圖。

## 聲明與授權

* **遊戲框架構思**：`fREE2HK`

* **最後更新日期**：`2026/12/23` (`v0.6a0225`)

* **授權聲明**：[LICENSE](https://github.com/fREE2HK/free2hk.github.io/blob/main/LICENSE)（僅限非商業用途）

* 此遊戲呈現效果及 HTML 程式碼均由 AI 製作，純粹自娛並不能作為商業用途。

* 歡迎任何人自行修改、複製或發布此 HTML 遊戲，同時請保留原遊戲框架構思者名稱（`fREE2HK`）。
