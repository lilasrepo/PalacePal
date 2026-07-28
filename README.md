# Palace Pal（繁中移植版 · TC13） / Traditional-Chinese Port

> 顯示死者迷宮系列副本的陷阱與被詛咒的寶藏可能位置。<br>
> Shows possible trap & Accursed Hoard locations in deep dungeons.

**繁體中文**：這是 **[Palace Pal](https://github.com/PunishXIV/PalacePal)** 的繁體中文客戶端移植版，對應 **FFXIV 7.20 / yanmucorp Dalamud API13（.NET 9）**。本專案僅做相容性移植，**非官方、非原作維護**；所有原始功能與設計著作權歸原作者 **Liza Carvelli (Puni.sh)**。

**English**: A Traditional-Chinese-client port of **[Palace Pal](https://github.com/PunishXIV/PalacePal)** targeting **FFXIV 7.20 / yanmucorp Dalamud API13 (.NET 9)**. Compatibility port only — **unofficial and not maintained by the original author**. All original work © **Liza Carvelli (Puni.sh)**.

---

## 這是什麼 / About

在死者宮殿、天之御柱與正統優雷卡奧爾托斯顯示可能的陷阱與「被詛咒的寶藏」位置。需搭配 Splatoon 來繪製畫面標記。

Shows possible trap and Accursed Hoard locations in Palace of the Dead, Heaven-on-High and Eureka Orthos. Requires Splatoon to render the on-screen draws.

## 需要的前置插件 / Required plugins

- **Splatoon (TC13)** — 用於繪製畫面標記 / required to render on-screen draws（本插件庫提供 / available in this repo）

## 安裝 / Installation

**繁體中文**
1. 使用 **XIVTCLauncher** 啟動繁體中文客戶端。
2. 遊戲內輸入 `/xlsettings` → 切到 **Experimental** 分頁 → **Custom Plugin Repositories（自訂插件庫）**。
3. 貼上下列網址並按 **+** 儲存：
   ```
   https://raw.githubusercontent.com/lilasrepo/DalamudPlugins/main/pluginmaster.json
   ```
4. 輸入 `/xlplugins`，搜尋 **Palace Pal (TC13)** → 安裝 → 啟用。

**English**
1. Launch the Traditional-Chinese client with **XIVTCLauncher**.
2. In-game, type `/xlsettings` → **Experimental** tab → **Custom Plugin Repositories**.
3. Add this URL and save with **+**:
   ```
   https://raw.githubusercontent.com/lilasrepo/DalamudPlugins/main/pluginmaster.json
   ```
4. Type `/xlplugins`, search **Palace Pal (TC13)** → Install → Enable.

## 對應版本 / Compatibility

| 項目 / Item | 版本 / Version |
|---|---|
| 遊戲 / Game | FFXIV 7.20（繁中客戶端 / TC client） |
| Dalamud | yanmucorp API13（.NET 9） |
| 移植自上游 / Ported from upstream | v4.15.0.0 |

## 原作與授權 / Credits & License

本專案 fork 自 **[PunishXIV/PalacePal](https://github.com/PunishXIV/PalacePal)**，授權沿用上游；所有原始功能著作權歸 **Liza Carvelli (Puni.sh)**。<br>
Forked from **[PunishXIV/PalacePal](https://github.com/PunishXIV/PalacePal)**. License follows upstream; all original work © **Liza Carvelli (Puni.sh)**.

## 免責聲明 / Disclaimer

第三方插件，使用風險自負。**移植相關問題請回報到本 repo 的 Issues，請勿打擾上游原作者。**<br>
Third-party plugin — use at your own risk. **For port-specific issues please open an Issue here; do not contact the upstream author.**
