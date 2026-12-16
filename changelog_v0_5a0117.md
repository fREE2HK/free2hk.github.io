# Pulse Anything Rhythm — `v0.5a0117` Changelog & Parameter Reference (EN / 繁中)

**Version**: `v0.5a0117`  
**Release Date**: `2026/12/17`  
**Baseline**: `v0.4a1214` (`2026/12/14`)  
**Scope**: `detectOnsets()` real-time spectral detection (**Local Audio** & **Browser Tab Audio** modes); Built-in Synth (Demo) retains its fixed-BPM sequencer.

---

## English

### 1. Overview

Without altering core hit judgment (`judgeLane`) or the base sampling pipeline (1024-pt FFT, 18-frame moving average, 2s dynamic floor), this update adds a toggleable **Chart Design Layer (`🎛️ Chart Design`)** above the generator (currently labeled **`Sampling Beta`**) and enables it by default.

| Item | Description |
| :--- | :--- |
| Version & Date | Updated from `v0.4a1214` (`2026/12/14`) to `v0.5a0117` (`2026/12/17`) |
| Primary Toggle | Added a two-row full-width `🎛️ Chart Design` toggle (`✨ On (Dynamic)` / `🎚️ Classic (v0.4)`) in the right control panel, persisted in `localStorage` (`pulse_chart_design_v1`) |
| Sampling Beta Tag | Added an amber `Sampling Beta` badge next to the title to indicate active tuning |
| Live Phase Badge | `#chartDesignPhaseBadge` displays current musical pacing: `Intro/Verse`, `Dynamic`, `Chorus Burst`, `Breather`, or `Classic` |
| Bilingual Hover Tooltip | Added a `?` icon next to the title (supports hover & keyboard focus) showing a concise EN/ZH summary and Classic fallback tip |
| Unchanged Defaults | Default note speed remains `520 px/s`, Audio Lookahead remains `0 ms`, and `⏳ Hold Notes` remains **OFF** by default |

### 2. Centralized Configuration (`CHART_DESIGN_CONFIG`)

All tuning parameters for the Chart Design Layer are centralized in the global `CHART_DESIGN_CONFIG` object for easy experimentation and adjustment.

#### Base Toggle & Default

| Parameter | Default | Description |
| :--- | :--- | :--- |
| `enabledByDefault` | `true` | Enables the Chart Design Layer by default; `'0'` in `localStorage` restores Classic mode |

#### Task 1: 12-Second Intensity Curve (Verse / Chorus Detection)

Samples long-window energy every `0.10s` (up to ~12s), compares it against the 2s short-window average (`globalAvg`) via `eRatio = globalAvg / Math.max(1, longAvg)`, and smoothly interpolates threshold and min-gap multipliers.

| Parameter | Default | Description |
| :--- | :--- | :--- |
| `longWindowSampleIntervalSec` | `0.10` | Sampling interval for the long-window energy history (seconds) |
| `longWindowMaxSamples` | `120` | Maximum samples retained (`120 × 0.10s = 12s`) |
| `minLongSamplesForCurve` | `15` | Minimum samples (`~1.5s`) required before curve phase detection activates |
| `verseRatioThreshold` | `0.88` | `eRatio < 0.88` classifies the section as `verse` (`Intro/Verse`) |
| `chorusRatioThreshold` | `1.14` | `eRatio > 1.14` classifies the section as `chorus` (`Chorus Burst`) |
| `verseThresholdMult` | `1.28` | Onset threshold multiplier in Verse (raises threshold to lower note density) |
| `chorusThresholdMult` | `0.78` | Onset threshold multiplier in Chorus (lowers threshold to boost note density) |
| `verseMinGapMult` | `1.22` | Global min-gap multiplier in Verse (wider spacing) |
| `chorusMinGapMult` | `0.82` | Global min-gap multiplier in Chorus (tighter bursts) |
| `curveLerpAlpha` | `0.08` | Per-frame Lerp smoothing factor toward target multipliers |

#### Task 2: Energy-Gated Breather Windows

After a sustained run of notes and cooldown elapsed, waits for a natural energy valley (or forced note cap) to pause spawning briefly so players can catch their breath.

| Parameter | Default | Description |
| :--- | :--- | :--- |
| `breatherMinNotes` | `26` | Minimum notes spawned since the last breather before eligibility |
| `breatherMinElapsedSec` | `11.0` | Minimum cooldown since the last breather (seconds) |
| `breatherValleyRatio` | `0.94` | Triggers breather when `frameAvgEnergy < globalAvg × 0.94` |
| `breatherForceNotes` | `42` | Forces a breather if no valley occurs by `42` notes |
| `breatherDurationByDiff.easy` | `0.55` | Breather pause duration for Easy (seconds) |
| `breatherDurationByDiff.normal` | `0.45` | Breather pause duration for Normal (seconds) |
| `breatherDurationByDiff.hard` | `0.38` | Breather pause duration for Hard (seconds) |
| `breatherDurationByDiff.nightmare` | `0.30` | Breather pause duration for Nightmare (seconds) |
| `breatherDurationByDiff.hell` | `0.24` | Breather pause duration for Hell (seconds) |

#### Tasks 3 & 4: Difficulty Layering & Pattern Variation (`difficultyProfiles`)

Scales density bias, double-note threshold ratio, and hold bias per difficulty; enforces single-note caps (`effectiveMaxSimultaneous = 1`) throughout `easy` and during `normal` Verse sections.

| Difficulty | `densityBias` | `doubleRatio` | `holdBias` | Chord / Double-Note Rule |
| :--- | :--- | :--- | :--- | :--- |
| `easy` | `1.12` | `0.0` | `0.55` | Single-note only throughout |
| `normal` | `1.00` | `0.76` | `1.00` | Single-note cap in Verse; dynamic/chorus follow rules |
| `hard` | `0.92` | `0.70` | `1.15` | Scaled by dynamic threshold and min-gap |
| `nightmare` | `0.86` | `0.64` | `1.25` | Scaled by dynamic threshold and min-gap |
| `hell` | `0.82` | `0.58` | `1.35` | Scaled by dynamic threshold and min-gap |

**Hold Notes Permission & Scaling**:
* `holdNotesEnabled` remains **OFF** by default; design-layer scaling in `maybeCreateHoldDuration()` only applies when the user enables Hold Notes.
* Spawn probability formula: `Math.min(0.60, 0.26 * _designHoldMult * _diffHoldBias)`.
* Phase multiplier `_designHoldMult`: `1.45` in `chorus`, `0.55` in `verse`, and `1.0` in `normal` or Classic mode.

### 3. UI & Storage Details

| Item | Selector / Key | Description |
| :--- | :--- | :--- |
| Preference Storage | `localStorage['pulse_chart_design_v1']` | `'1'` = Chart Design Layer ON (default), `'0'` = Classic (`v0.4`) |
| Title & Beta Tag | `#labelChartDesign`, `#labelChartDesignBeta` | Renders `🎛️ Chart Design` and `Sampling Beta` / `測試取樣中` |
| Live Phase Badge | `#chartDesignPhaseBadge` | Updates DOM only when the phase key changes (zero per-frame overhead) |
| Hover Tooltip | `#tooltipChartDesign` | Supports hover & `tabindex="0"` focus; dynamically localized on language switch |
| Toggle Buttons | `.designmode-btn[data-design="on"\|"off"]` | Two-row full-width buttons (`py-2`, `text-xs`) with active border & glow |

---

## 繁體中文

### 一、改動總覽

本次更新在不改動核心打擊判定（`judgeLane`）與基礎採樣管線（1024-pt FFT、18 幀移動平均、2 秒動態底噪）的前提下，於生成管線上方加入可即時切換的 **「🎛️ 譜面設計層（Chart Design Layer）」**（目前標示為 **`測試取樣中` / `Sampling Beta`**），並預設為開啟。

| 項目 | 說明 |
| :--- | :--- |
| 版本與日期 | 由 `v0.4a1214`（`2026/12/14`）更新至 `v0.5a0117`（`2026/12/17`） |
| 核心開關 | 右側控制欄新增 `🎛️ 譜面設計層` 兩列式大型切換鍵（`✨ 開啟（動態譜面）`／`🎚️ 經典（v0.4 原版）`），狀態儲存於 `localStorage`（鍵名：`pulse_chart_design_v1`） |
| 測試取樣標示 | 標題旁新增琥珀色 `測試取樣中`（英文 `Sampling Beta`）標籤，提示玩家此層仍在調校中 |
| 即時段落顯示 | 開關右側 `#chartDesignPhaseBadge` 依目前音樂狀態顯示：`前奏/主歌`、`動態段落`、`副歌爆發`、`呼吸休止`、`經典原版` |
| 雙語懸浮說明 | 標題旁新增 `?` 圖示，懸停或聚焦時向上顯示繁中／英文功能摘要與經典模式切換提示 |
| 預設維持不變 | 音符預設下落速度維持 `520 px/s`、Audio Lookahead 維持 `0 ms`、`⏳ 長按音符` 預設維持關閉 |

### 二、集中參數設定（`CHART_DESIGN_CONFIG`）

所有譜面設計層的調校參數皆集中於全域物件 `CHART_DESIGN_CONFIG`，方便後續實驗與微調。

#### 1. 基礎開關與預設值

| 參數名稱 | 預設值 | 說明 |
| :--- | :--- | :--- |
| `enabledByDefault` | `true` | 預設開啟譜面設計層；若 `localStorage` 存有 `'0'` 則還原為經典原版 |

#### 2. 任務一：12 秒強度曲線（Verse / Chorus 段落識別）

透過每 `0.10s` 取樣一次的長窗口均線（約 12 秒），對比既有的 2 秒短窗口均線（`globalAvg`），計算能量比值 `eRatio = globalAvg / Math.max(1, longAvg)`，再以線性內插平滑套用門檻與間隔倍率。

| 參數名稱 | 預設值 | 說明 |
| :--- | :--- | :--- |
| `longWindowSampleIntervalSec` | `0.10` | 長窗口能量取樣間隔（秒） |
| `longWindowMaxSamples` | `120` | 長窗口最大樣本數（`120 × 0.10s = 12 秒`） |
| `minLongSamplesForCurve` | `15` | 至少累積 `15` 筆（約 `1.5 秒`）後才啟用段落判定 |
| `verseRatioThreshold` | `0.88` | `eRatio < 0.88` 時判定為 `verse`（前奏／主歌） |
| `chorusRatioThreshold` | `1.14` | `eRatio > 1.14` 時判定為 `chorus`（副歌爆發） |
| `verseThresholdMult` | `1.28` | 主歌段落觸發門檻倍率（提高門檻以降低音符密度） |
| `chorusThresholdMult` | `0.78` | 副歌段落觸發門檻倍率（降低門檻以提升音符密度） |
| `verseMinGapMult` | `1.22` | 主歌段落全域最小音符間隔倍率（拉開間隔） |
| `chorusMinGapMult` | `0.82` | 副歌段落全域最小音符間隔倍率（允許更緊湊連段） |
| `curveLerpAlpha` | `0.08` | 每幀向目標倍率平滑過渡的 Lerp 係數，避免段落切換突兀 |

#### 3. 任務二：能量閘控呼吸休止（Energy-Gated Breather）

採用能量谷值觸發機制：自上次休止結束後，須同時滿足「累積音符數」與「經過秒數」條件，並在音樂能量回落至谷值（或達到強制上限）時插入短暫喘息窗，暫停生成新音符。

| 參數名稱 | 預設值 | 說明 |
| :--- | :--- | :--- |
| `breatherMinNotes` | `26` | 觸發呼吸休止前須累積的最少音符數 |
| `breatherMinElapsedSec` | `11.0` | 距上次呼吸休止的最短冷卻時間（秒） |
| `breatherValleyRatio` | `0.94` | 當前幀能量低於 `globalAvg × 0.94` 時視為能量谷值並觸發休止 |
| `breatherForceNotes` | `42` | 若一直未出現谷值，累積滿 `42` 顆音符時強制插入呼吸休止 |
| `breatherDurationByDiff.easy` | `0.55` | Easy 難度呼吸休止時長（秒） |
| `breatherDurationByDiff.normal` | `0.45` | Normal 難度呼吸休止時長（秒） |
| `breatherDurationByDiff.hard` | `0.38` | Hard 難度呼吸休止時長（秒） |
| `breatherDurationByDiff.nightmare` | `0.30` | Nightmare 難度呼吸休止時長（秒） |
| `breatherDurationByDiff.hell` | `0.24` | Hell 難度呼吸休止時長（秒） |

#### 4. 任務三與任務四：難度分層與花樣變化（`difficultyProfiles`）

依所選難度套用不同的密度偏向、雙押門檻係數與長按權重；`easy` 全程與 `normal` 主歌段落強制單押（`effectiveMaxSimultaneous = 1`）。

| 難度 | `densityBias`（門檻倍率） | `doubleRatio`（雙押門檻係數） | `holdBias`（長按傾向倍率） | 單雙押限制 |
| :--- | :--- | :--- | :--- | :--- |
| `easy` | `1.12` | `0.0` | `0.55` | 全程強制單押 |
| `normal` | `1.00` | `0.76` | `1.00` | 主歌段強制單押；動態／副歌依規則 |
| `hard` | `0.92` | `0.70` | `1.15` | 依動態門檻與間隔判定 |
| `nightmare` | `0.86` | `0.64` | `1.25` | 依動態門檻與間隔判定 |
| `hell` | `0.82` | `0.58` | `1.35` | 依動態門檻與間隔判定 |

**長按音符（Hold Notes）權限與計算**：
* 長按音符開關（`holdNotesEnabled`）預設仍為 **關閉**；僅當玩家手動開啟後，才會在 `maybeCreateHoldDuration()` 套用設計層加權。
* 生成機率公式：`Math.min(0.60, 0.26 * _designHoldMult * _diffHoldBias)`。
* 段落加權 `_designHoldMult`：副歌（`chorus`）為 `1.45`、主歌（`verse`）為 `0.55`、一般段落或經典模式為 `1.0`。

### 三、介面與本地儲存異動明細

| 項目 | 識別碼 / 鍵名 | 說明 |
| :--- | :--- | :--- |
| 偏好設定儲存 | `localStorage['pulse_chart_design_v1']` | `'1'` 表示開啟譜面設計層（預設），`'0'` 表示經典（v0.4 原版） |
| 標題與標籤 | `#labelChartDesign`、`#labelChartDesignBeta` | 顯示 `🎛️ 譜面設計層` 與 `測試取樣中`／`Sampling Beta` 標籤 |
| 段落即時徽章 | `#chartDesignPhaseBadge` | 僅在狀態文字變更時更新 DOM，避免每幀重繪造成效能損耗 |
| 懸浮說明元件 | `#tooltipChartDesign` | 支援滑鼠懸停與鍵盤聚焦（`tabindex="0"`），隨語言切換同步更新中／英文說明 |
| 切換按鈕群組 | `.designmode-btn[data-design="on"|"off"]` | 兩列式全寬雙欄按鈕（`py-2`、`text-xs`），選中態具外框與微光陰影 |
