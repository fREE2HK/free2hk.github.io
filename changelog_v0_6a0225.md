# Pulse Anything Rhythm — `v0.6a0225` Changelog & Parameter Reference (EN / 繁中)

**Version**: `v0.6a0225`  
**Release Date**: `2026/12/23`  
**Previous Version**: `v0.5a0117` (`2026/12/17`)  
**Stable Baseline**: `v0.4a1214` (`2026/12/14`, **Classic** mode completely untouched)  
**Scope**: Dynamic Chart Design Layer (`detectOnsets()` for **Local Audio** & **Browser Tab Audio**), UI status badges, local privacy notice, bilingual alerts/badges, and repository docs.

---

## English

### 1. Summary of Changes

* **Peak State Density Refinement (`Sampling Beta`)**: Tightened Peak-state thresholds and extended double-note cooldown inside `CHART_DESIGN_CONFIG` to eliminate excessive note bursts during loud passages while preserving smooth pacing contrast against `Low Energy`.
* **Neutral Live-Energy State Badges**: Replaced song-structure wording (`Verse`, `Chorus+`, `Breather`) with neutral real-time energy state labels (`Low Energy`, `Dynamic`, `Peak`, `Cooldown`), corrected `Cooldown` badge color to **amber**, added pulsing indicator dots on `Peak` and `Cooldown`, and synced the `?` hover tooltip.
* **Local-Only Privacy Notice**: Added `"Files are never uploaded; all processing runs locally."` to the Local Audio description (`#fileHint` and `I18N`).
* **Full Bilingual Alert & Status Audit**: Introduced `showAlertBi()` and `setStatusBadgeBi()` and wired them into `applyLanguage()` so all **14** alert/toast messages, all source status badges, and mode BPM labels (`LIVE FFT` / `TAB CAPTURE`) translate immediately when toggling `繁中 / EN`—even while already visible on screen.
* **Documentation & License Sync**: Updated `README.md` (`v0.6a0225`, tuned Peak rules, neutral badges, and **`[LICENSE](./LICENSE)`** link) and `devlog.html`.

### 2. `CHART_DESIGN_CONFIG` Parameter Changes (`v0.5a0117` → `v0.6a0225`)

All changes apply strictly when `chartDesignEnabled === true`. When switched to **`Classic (v0.4)`**, multipliers remain `1.0` and all Design Layer rules are skipped.

| Parameter | `v0.5a0117` | `v0.6a0225` | Effect |
| :--- | :--- | :--- | :--- |
| `chorusRatioThreshold` | `1.14` → `1.20` | **`1.24`** | Requires a clearer energy rise to trigger `Peak` |
| `chorusThresholdMult` | `0.78` → `0.88` | **`0.95`** | Nearly matches baseline sensitivity to cut reverb/noise hits |
| `chorusMinGapMult` | `0.82` → `0.94` | **`1.00`** | Preserves each tier's original minimum note gap |
| `minFloorMult` | — → `0.82` | **`0.90`** | Stricter safety floor when stacked with `densityBias` |
| `chorusDoubleCooldownSec` | — → `0.45s` | **`0.85s`** | Prevents rapid back-to-back forced double-notes |
| `doubleRatio` (`normal` / `hard` / `nightmare` / `hell`) | `0.76 / 0.70 / 0.64 / 0.58` → `0.88 / 0.82 / 0.76 / 0.70` | **`0.96 / 0.90 / 0.84 / 0.78`** | Requires a stronger secondary lane before adding a double |

### 3. Live State Badge Mapping

| Internal Key | Previous (ZH / EN) | New (ZH / EN) | Color & Indicator |
| :--- | :--- | :--- | :--- |
| `classic` | `經典原版` / `Classic` | `經典原版` / `Classic` | Slate |
| `verse` | `前奏/主歌` / `Verse` | **`取樣緩衝`** / **`Low Energy`** | Sky blue |
| `normal` | `動態段落` / `Dynamic` | **`動態段落`** / **`Dynamic`** | Cyan |
| `chorus` | `副歌爆發` / `Chorus+` | **`峰值觸發`** / **`Peak`** | Fuchsia + pulsing dot |
| `breather` | `呼吸休止` / `Breather` | **`間隔冷卻`** / **`Cooldown`** | Amber + pulsing dot |

### 4. Bilingual Alert & Status Helpers

* `showAlertBi(zhMsg, enMsg, type)` stores active bilingual payload (`currentAlertBi`) so toggling language re-renders visible alerts in place.
* `setStatusBadgeBi(zhText, enText, active)` stores active status state (`currentStatusBi`) so `applyLanguage()` updates `#sourceStatusBadge` immediately.
* Covers: browser tab capture unsupported/denied/no-audio-track/connected, missing file, playback error, Konami hint/toggle, Hell 6-Key guard/auto-switch, manual copy link, Instagram share, plus all 8 source/game status states.

---

## 繁體中文

### 一、改動總覽

* **「峰值觸發」密度再收斂（測試取樣中）**：進一步收緊 `CHART_DESIGN_CONFIG` 內的高能段門檻並拉長補雙押冷卻時間，減少高能量段落的異常密集感，同時保留與 `取樣緩衝` 之間的起伏對比。
* **中性即時狀態標籤更名與圓點提示**：考量即時頻譜取樣無法預知歌曲結構，將原「主歌／副歌／呼吸休止」改為中性狀態名稱（**`取樣緩衝` / `動態段落` / `峰值觸發` / `間隔冷卻`**），校正 `間隔冷卻` 為**琥珀色**，並於 `峰值觸發` 與 `間隔冷卻` 加入脈衝小圓點；同步更新 `?` 懸浮說明。
* **本機運算隱私提示**：於本機音檔提示文字（`#fileHint` 與 `I18N`）補上 **「所有檔案不會上傳，只供本機運算。」**（英文版同步補齊）。
* **全站提示與狀態標籤雙語化複檢**：新增 `showAlertBi()` 與 `setStatusBadgeBi()` 並整合進 `applyLanguage()`，涵蓋全部 **14 組** 提示訊息、全部來源／遊戲狀態徽章與模式 BPM 顯示（`LIVE 分析 / LIVE FFT`、`TAB 擷取 / TAB CAPTURE`），切換 **`繁中 / EN`** 時畫面上的文字會即時翻譯。
* **文件與授權連結同步**：更新 `README.md`（版本號 `v0.6a0225`、調校後規則、新標籤名稱，並補上 **`[LICENSE](./LICENSE)`** 連結）及 `devlog.html`。

### 二、`CHART_DESIGN_CONFIG` 參數調整明細（`v0.5a0117` → `v0.6a0225`）

所有調整僅在 **`chartDesignEnabled === true`**（開啟「動態譜面」）時生效；切回 **`經典（v0.4 原版）`** 時倍率維持 `1.0`，完全不影響原版邏輯。

| 參數名稱 | `v0.5a0117` 紀錄 | `v0.6a0225` 新值 | 調整效果 |
| :--- | :--- | :--- | :--- |
| `chorusRatioThreshold` | `1.14` → `1.20` | **`1.24`** | 僅能量明顯拉升時才進入 `峰值觸發` |
| `chorusThresholdMult` | `0.78` → `0.88` | **`0.95`** | 貼近原版偵測門檻，減少殘響與雜訊誤觸 |
| `chorusMinGapMult` | `0.82` → `0.94` | **`1.00`** | 不再壓縮各難度原本的最小音符間隔 |
| `minFloorMult` | — → `0.82` | **`0.90`** | 收緊與高難度 `densityBias` 疊加後的安全下限 |
| `chorusDoubleCooldownSec` | — → `0.45s` | **`0.85s`** | 拉長副軌補雙押冷卻，改為偶爾點綴 |
| `doubleRatio`（`normal` / `hard` / `nightmare` / `hell`） | `0.76 / 0.70 / 0.64 / 0.58` → `0.88 / 0.82 / 0.76 / 0.70` | **`0.96 / 0.90 / 0.84 / 0.78`** | 副軌道能量須明顯突出才補第二顆音符 |

### 三、狀態標籤對照表

| 內部狀態鍵 | 原名稱（中 / 英） | 新名稱（中 / 英） | 顏色與提示樣式 |
| :--- | :--- | :--- | :--- |
| `classic` | `經典原版` / `Classic` | `經典原版` / `Classic` | 灰（Slate） |
| `verse` | `前奏/主歌` / `Verse` | **`取樣緩衝`** / **`Low Energy`** | 藍（Sky） |
| `normal` | `動態段落` / `Dynamic` | **`動態段落`** / **`Dynamic`** | 青（Cyan） |
| `chorus` | `副歌爆發` / `Chorus+` | **`峰值觸發`** / **`Peak`** | 紫紅（Fuchsia）＋脈衝小圓點 |
| `breather` | `呼吸休止` / `Breather` | **`間隔冷卻`** / **`Cooldown`** | 琥珀（Amber）＋脈衝小圓點 |

### 四、雙語提示與狀態管理

* `showAlertBi(zhMsg, enMsg, type)` 保留當前雙語訊息（`currentAlertBi`），切換語系時若提示列仍在顯示中會即時翻譯更新。
* `setStatusBadgeBi(zhText, enText, active)` 保留當前雙語狀態（`currentStatusBi`），於 `applyLanguage()` 中同步更新 `#sourceStatusBadge`。
* 已完整覆蓋：分頁音訊不支援／取消授權／未偵測音訊軌／已連線、未選擇檔案、無法播放、Konami Code 提示與開關、地獄 6 鍵限制與自動切換、手動複製連結、Instagram 分享提示，以及全部 8 種來源與遊戲進行狀態。
