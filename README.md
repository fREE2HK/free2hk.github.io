# Pulse Anything Rhythm `v 0.32b1717 `

> **Anything Can Drive the Beat** —— A pure front-end, browser-audio-driven 4-key / 6-key rhythm game.

[English](#features) | [繁體中文](#繁體中文說明)

* **Play Online**: <https://free2hk.github.io/>

* **Recommended Browsers**: Desktop **Google Chrome** or **Microsoft Edge** on Windows / macOS (full support for browser tab audio capture and low-latency Web Audio API)

## Features

### 1. Three Audio Sources — Play Anywhere

* **Built-in Synth Tracks (12 Original Tracks)**: Ready to play immediately with no file uploads or permissions required, featuring 12 synthesized electronic tracks from 92 to 160 BPM.

* **Local Audio Files**: Supports `MP3`, `WAV`, `OGG`, `M4A`, and more. Real-time spectral energy analysis automatically generates note charts synced to your music.

* **Browser Tab Audio Capture**: On `https://` pages, capture live audio from any other browser tab (such as YouTube or Spotify Web) and play along to the beat. You can also customize the displayed track title via the **Set Track Name** (`設定曲名`) button at the top.

### 2. 4-Key / 6-Key Modes & Dual Spectrum Detection

* **Key Modes**: Switch between **4-Key (`D` `F` `J` `K`)** and **6-Key (`S` `D` `F` `J` `K` `L`)**, supporting both keyboard input and mouse / touch controls.

* **Full Spectrum Mode**: Uses real-time FFT spectral flux detection to map kick, snare, melody, and hi-hat frequencies across lanes.

* **Pure Vocal Mode (300–3,600 Hz)**: Filters out heavy sub-bass kicks and high-frequency cymbals to focus purely on vocal frequencies for note generation.

### 3. Five Difficulty Levels

| Difficulty | Cooldown | Max Notes / Frame | Default Speed | Notes | 
| ----- | ----- | ----- | ----- | ----- | 
| **Easy** | `0.34s` | 1 | `420 px/s` | Great for learning the rhythm | 
| **Normal** | `0.22s` | 2 | `520 px/s` | Balanced default experience | 
| **Hard** | `0.14s` | 2 | `660 px/s` | Fast scrolling & dense onset triggers | 
| **Nightmare (惡夢)** | `0.10s` | 3 | `720 px/s` | High-density 3-note chord drops | 
| **Hell (地獄 最變態)** | `0.08s` | 4 | `780 px/s` | **6-Key mode only** | 

### 4. Lookahead Audio Sync & Independent SFX Control

* **Audio Lookahead Sync**: Uses a Web Audio delay buffer so audio beats align precisely with notes reaching the judgment line, with **100 ms** step adjustments from `-1000 ms` (advance) to `+1000 ms` (delay).

* **Independent Dual Volume**: Automatically sets Main Volume to `40%` for Built-in Synth / Local Audio Files and `0%` for Browser Tab Capture (to prevent double-audio echo). Hit SFX toggle and volume are routed independently and unaffected by Main Volume.

### 5. Enhanced Visuals & Hit Feedback

* Falling notes feature neon motion trails, and key presses trigger full-lane light beams.

* Hits trigger glowing particle bursts, dual shockwave rings, subtle screen shake, and layered synthesized percussion SFX.

* Reaching `20` (FEVER) and `50` (SUPER FEVER) combos activates pulsing border auras, while track time progress and `PERFECT / GOOD / OK / MISS / MAX` stats display live above the playfield.

## How to Play

1. **Choose an Audio Source**: Select **Built-in Synth** (`內建電音`), upload a **Local Audio File** (`本機音樂檔`), or click **Browser Tab** (`瀏覽器分頁`) and check **"Share tab audio"** in the prompt.

2. **Customize Mode & Feel**: Pick **4-Key** or **6-Key**, **Full Spectrum** or **Pure Vocal**, and adjust difficulty and note speed.

3. **Start Playing**: Click **Start** (`開始遊戲`) and press the matching keys (`D F J K` or `S D F J K L`) or tap the on-screen lane buttons when notes reach the judgment line.

4. **Judgment & Scoring**: Hits are graded as `PERFECT`, `GOOD`, `OK`, or `MISS`. Consecutive hits build your Combo and score multiplier; missing a note resets your Combo.

## Credits & License

* **Game Framework Concept**: `fREE2HK`

* **Last Updated**: `2026/12/06` (`v 0.32b1717 `)

* All visual effects and HTML/JS source code in this game were created by AI purely for personal entertainment and must not be used for commercial purposes.

* Anyone is welcome to modify, copy, or redistribute this HTML game, provided that the original game framework creator's name (`fREE2HK`) is retained.

# 繁體中文說明

> **萬物皆可擷取節奏** —— 一款純前端、由瀏覽器音訊即時驅動的 4 鍵／6 鍵音樂節奏遊戲。

* **線上遊玩**：<https://free2hk.github.io/>

* **建議瀏覽器**：Windows / macOS 桌面版 **Google Chrome** 或 **Microsoft Edge**（完整支援分頁音訊擷取與低延遲 Web Audio API）

## 遊戲特點

### 1. 三種音樂來源，隨時開打

* **內建電音（12 首原創曲目）**：無需上傳檔案或任何權限，內建 92–160 BPM 多種電子風格合成曲目，開啟即可試玩。

* **本機音樂檔**：支援匯入 `MP3`、`WAV`、`OGG`、`M4A` 等常見音訊格式，系統會即時分析音訊頻譜能量並自動生成對應譜面。

* **瀏覽器分頁音訊擷取**：在 `https://` 網址下，可透過「擷取瀏覽器分頁音訊」直接同步另一個分頁播放的音樂（如 YouTube、Spotify Web 等），並可透過頁面上方的「設定曲名」自訂顯示曲目名稱。

### 2. 4 鍵／6 鍵雙模式與雙頻段擷取

* **按鍵模式**：支援 **4 鍵（`D` `F` `J` `K`）** 與 **6 鍵（`S` `D` `F` `J` `K` `L`）**，同時支援鍵盤敲擊與螢幕滑鼠／觸控點擊。

* **全頻段模式**：透過即時 FFT 頻譜分析偵測能量突波，將低音鼓、軍鼓、主旋律與鈸分配到對應軌道。

* **純人聲頻段模式（300–3,600 Hz）**：過濾低頻大鼓與高頻鈸聲，專注擷取歌曲人聲頻譜作為拍子輸出依據。

### 3. 五段難度分級

| 難度 | 冷卻間隔 | 單幀最多落鍵 | 預設下落速度 | 備註 | 
| ----- | ----- | ----- | ----- | ----- | 
| **簡單 Easy** | `0.34s` | 1 顆 | `420 px/s` | 適合新手熟悉節奏 | 
| **標準 Normal** | `0.22s` | 2 顆 | `520 px/s` | 預設均衡體驗 | 
| **困難 Hard** | `0.14s` | 2 顆 | `660 px/s` | 高速與密集突波判定 | 
| **惡夢** | `0.10s` | 3 顆 | `720 px/s` | 高密度三鍵同時落鍵 | 
| **地獄 最變態** | `0.08s` | 4 顆 | `780 px/s` | **限定 6 鍵模式遊玩** | 

### 4. 音訊預讀同步與獨立音效控制

* **音訊預讀同步**：利用 Web Audio 延遲緩衝讓音樂與音符到達判定線精準對齊，並支援以 **100 ms** 為區隔進行 `-1000 ms`（提前）至 `+1000 ms`（延遲）微調。

* **雙軌獨立音量**：切換至「內建電音」或「本機音樂檔」時主音量自動設為 `40%`；切換至「瀏覽器分頁」時主音量自動設為 `0%`（避免與原分頁聲音重疊）。打擊音效開關與音量獨立輸出，不受主音量影響。

### 5. 強化視覺與打擊回饋

* 下落音符附帶霓虹拖尾光暈，按鍵時觸發全軌高亮光柱。

* 擊中音符時觸發發光粒子爆裂、雙層衝擊環、畫面微震與三層複合合成打擊音效。

* 連擊達 `20`（FEVER）與 `50`（SUPER FEVER）時開啟邊框脈動發光特效，曲譜上方同步顯示曲目時間進度與 `PERFECT / GOOD / OK / MISS / MAX` 統計。

## 玩法說明

1. **選擇音樂來源**：在左側「1. 選擇音樂來源」挑選 **內建電音**、上傳 **本機音樂檔**，或點擊 **瀏覽器分頁** 並於彈窗中勾選「分享分頁音訊」。

2. **調整模式與手感**：選擇 **4 鍵** 或 **6 鍵**、**全頻段** 或 **純人聲頻段**，並挑選適合的難度與下落速度。

3. **開始遊戲**：點擊 **開始遊戲**，當音符落到下方判定線時，按下對應的鍵盤按鍵（`D F J K` 或 `S D F J K L`）或點擊下方軌道按鈕。

4. **判定與計分**：依精準度分為 `PERFECT`、`GOOD`、`OK` 與 `MISS`；連續擊中可累積 Combo 與分數倍率，漏接則會中斷連擊。

## 聲明與授權

* **遊戲框架構思**：`fREE2HK`

* **最後更新日期**：`2026/12/06`（`v 0.32b1717 `）

* 此遊戲呈現效果及 HTML 程式碼均由 AI 製作，純粹自娛並不能作為商業用途。

* 歡迎任何人自行修改、複製或發布此 HTML 遊戲，同時請保留原遊戲框架構思者名稱（`fREE2HK`）。
