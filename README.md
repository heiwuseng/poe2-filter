# 黑小僧过滤器 · Rogue Monk PoE2 Filter

Free visual item filter editor and regex builder for Path of Exile 2.

**[Download Rogue Monk v2.24.0 for Windows x64 · English / 日本語 / 한국어 / 繁體中文 / 简体中文 · 107 MiB](https://github.com/heiwuseng/poe2-filter/releases/download/v2.24.0/RogueMonk_PoE2_Filter_v2.24.0_win-x64.zip)**

## 黑小僧过滤器 v2.24.0 中文版 · 国服、国际服通用

**[下载 Windows 中文整包（x64，约 47 MB）](https://github.com/heiwuseng/poe2-filter/releases/download/v2.24.0/HeiXiaoSeng_Filter_v2.24.0_zh_lite.zip)**　·　[更新说明与校验文件](https://github.com/heiwuseng/poe2-filter/releases/tag/v2.24.0)　·　[网盘备用与安装说明](https://docs.qq.com/doc/DWGhZREpaZVJPamFZ)

**已经在用七槽版？** 打开软件按提示更新，或点「设置 → 检查更新」。如果网盘里暂时只看到较早的七槽版，也可以在线升级。

**2.24.0 更新什么？**
- **标签字号调节彻底修复并扩至 `-12 ～ +18`**：修补通货、传奇、金币、装备物等与外部导入 `.filter` 此前不跟随字号调节的死角；升级为滑块 + 5 个快捷档位（上限遵守游戏 45 号），首页底栏新增字号胶囊一键直达。
- **全类统一配色、4 MB 膨胀修复、`.filter` 导出与拖拽换档**：新增「全类统一配色」开关（默认关闭）；修复批量改外观超 4 MB 报错与卡顿；修复 `.filter` 原生保存导出；支持画布拖拽直接升档/降档及右键直达 T0–T5。
- **正则搜索 1.0 & 默认物价 & 内置可选物价补丁 v1.2.4**：合入引路石 / 石板 / 珠宝 / 29 类商店装备正则搜索（默认国服简体），刷新 Conquerors of Wraeclast 赛季 22 类默认物价，并内置可选物价补丁 v1.2.4（默认关闭，仅主动开启时才改游戏文件）。

**修改后怎么生效？** 底材速查输入关键词会搜索全部底材。画布上的白、蓝、黄分别设置。修改后点「一键安装」，在游戏里刷新列表，选择安装提示中的文件名。

退出时，工具会短暂等待 WebView2 保存设置。更新后重启时，如果系统提示资源占用，工具会自动重试。若仍打不开，请稍等片刻，从原入口重新打开。无需清理存档。

手动回退到中文 2.23.2 后，旧版可能仍提示资源占用。建议回退前备份方案，遇到提示后稍等几秒，再从原入口打开。

### 怎么腾出空槽？

点「当前槽 → 删除方案」，找到要删的方案，先备份再确认。七槽已满时也能从导入页直接腾位置。删除最后一份方案时，工具会在另一个槽新建全显示方案。游戏里已安装的文件会保留。

想继续编辑，请在「备份当前槽」保存 JSON，并单独保留自定义音频。游戏用的 .filter 文件重新导入时按原文读取，现已支持整体缩放标签字号。

### 导入别人分享的过滤器后没声音？

更新后选中原槽位，即使显示「已安装」，也请再点一次「一键安装」，然后到游戏里刷新并选中这份过滤器。工具会自动找回随包的声音。点「掉落声音」可以换包或恢复原声。没有收到的私人音频可以单独补成标准落地声。

### 第一次用，或从 1.x 换过来

1. 关闭旧版，保留原文件夹。将下载的 `HeiXiaoSeng_Filter_v2.24.0_zh_lite.zip` 完整解压到新文件夹，双击「黑小僧过滤器.exe」。
2. 选一个槽位。想沿用旧方案，可以从首页或「导入 / 导出」复制旧方案当前阶段的设置，再核对隐藏清单、特殊保护和自定义声音。
3. 点「一键安装」，进入游戏的物品过滤设置，刷新并选中刚安装的文件。需要一次装多份时，点「批量安装」。

### 按 T 阶筛选装备

打开「装备 → 物等 / T 阶 → 修改门槛」，可给未鉴定蓝装、黄装分别设置最低 T 阶。想只按阶级筛选，选「不限物等」。白装、传奇和已鉴定装备不受 T 阶限制。

**修改后保存到当前槽，重新点「一键安装」，再到游戏里刷新。** 更新客户端不会自动重装游戏里的过滤器。

支持 Windows 10 / 11 x64。缺少 .NET 8 桌面运行时（x64）或 WebView2 时，请按启动提示安装。中文版 v2.24.0 不发送使用统计。检查更新、浏览社区和刷新行情会联网。

## Rogue Monk PoE2 Filter v2.24.0 · Multilingual edition

**Already using seven slots?** Update on launch or check for updates in Settings. If a shared filter lost its bundled sounds, select the existing slot and click **Install current** again, then refresh the in-game filter list. Use **Drop sounds** to change packs or restore the original sound settings.

**What's new in 2.24.0?**
- **Fixed label font-size scaling (`-12` to `+18`)**: Currency, Uniques, Gold, gear level rules, and imported `.filter` files all follow the font-size offset now. Upgraded to a slider + 5 quick presets (capped at PoE2's 45 max) with a quick-jump badge on the bottom bar.
- **Unified Colors, 4 MB fix, `.filter` export & drag-to-tier**: Added a **Unified Colors** toggle (off by default), fixed 4 MB compile bloat on bulk style overrides, fixed `.filter` Save-As export, and added canvas drag-to-tier (`T0–T5 / Hide`) plus right-click direct tier moves.
- **Regex Search 1.0, 1.0 prices & optional Price Patch v1.2.4**: Merged Regex Search 1.0 (Waystones, Tablets, Jewels, 29 vendor gear classes), refreshed built-in Conquerors of Wraeclast 22-category price snapshot, and bundled optional Price Patch v1.2.4 (off by default).

**After editing** check the selected rarity, click **Install current**, refresh the in-game filter list and choose the filename shown by the installer. A new base search includes unselected items. Settings for Normal, Magic and Rare drops are separate.

The app automatically retries if WebView2 is busy during startup. If the resource is still in use, wait a moment and reopen the app from your usual shortcut. Keep your saved plans.

**Need a free slot?** Select **Delete plan** from the slot menu and back up your plan before confirming. Deleting the last plan opens a fresh show-all plan in another slot. Installed files stay in place. Save a JSON backup to keep editing, and copy custom audio separately.

Rogue Monk has **seven independent slots**. Start with one of four presets or build your own filter in slots 05–07. Install just the current slot or select several with **Batch install**.

1. **Install or upgrade from 1.x.** Download the [Windows ZIP](https://github.com/heiwuseng/poe2-filter/releases/download/v2.24.0/RogueMonk_PoE2_Filter_v2.24.0_win-x64.zip), keep your old folder, and extract the entire archive to a new folder. Run `RogueMonkPoE2Filter.exe`. Windows 10 or 11 x64 and WebView2 are required. The .NET runtime is included.
2. **Keep an existing setup.** Use **Copy legacy filters** to copy the active stage from an older international profile into an empty slot. Check your hidden items, protected items and custom sounds.
3. **Filter by tier.** Go to **Gear → Level / Tier → Edit rules**. Choose separate minimum tiers for unidentified Magic and Rare items. Choose **Any level** to filter by tier alone. For example, T4+ on Rare rings keeps tiers 4 and 5. Explicit pickup and protection rules still apply.
4. Save your changes and click **Install current**. Refresh the filter list in Path of Exile 2 and select the new filter. Repeat this step after changing rules.

English is the default. Switch languages in **Settings**. Some newer controls may still appear in English or Chinese. This edition sends no usage counts.

---

## Open-Source Data (`data/` & `templates/`)

Filter rules, item catalogs, starter templates, skins, and interface translations in [`data/`](data/README.en.md) and [`templates/`](templates/index.json) are licensed under **CC BY-NC-SA 4.0** (see [`data/LICENSE.md`](data/LICENSE.md)): free to use, modify, and share with attribution for non-commercial purposes under the same license.

Feedback, bug reports, and pull requests are welcome via GitHub Issues / PRs (see [`data/CONTRIBUTING.en.md`](data/CONTRIBUTING.en.md) / [`data/CONTRIBUTING.md`](data/CONTRIBUTING.md)).

- YouTube (English): **Rogue Monk**
- 抖音 / B站 / 小红书：**叛逃的黑武僧**
