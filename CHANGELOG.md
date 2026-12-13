# 更新日志

## 中文

### v1.1.0（2026-12-13）

- 变更：Codex 顶档默认名称从 `gpt-6-astra` 改为 `gpt-6.3-astra`。其他三个名字没变。
- 变更：顶档只放最新一代里最高的模型，旧一代不作备用。经理的模型单独选，不跟着顶档换。
- 修复：测试文件写死了模型名，按说明改了 `config.json` 后跑测试会失败。现在测试从 `config.json` 读取名字。
- 变更：`references/models.md` 不再写具体模型名，换模型只改 `config.json`。
- 新增：README 的“换新模型”和升级步骤；本更新日志。
- 升级注意：任务卡里写了 `requestedModel: gpt-6-astra` 的，要改成新名字，或在 `config.json` 里改回。本机 Codex 不支持 6.3 的，先更新 Codex 或改回旧名字。
- 没变：路由脚本、额度阈值、两个顶档入口。

### v1.0.2（2026-12-12）

- README 新增“选哪个版本”。

### v1.0.1（2026-12-12）

- 重写中文介绍，新增英文介绍，更正灵感来源，新增 README 检查脚本。

### v1.0.0（2026-12-12）

- 第一个版本。

## English

### v1.1.0 (2026-12-13)

- Changed: the default Codex top name from `gpt-6-astra` to `gpt-6.3-astra`. The other three names are unchanged.
- Changed: top uses only the highest model in the latest generation. Older generations are not fallbacks. The manager's model is selected separately and does not follow top changes.
- Fixed: tests used hardcoded model names and failed after users changed `config.json` as instructed. Tests now read the names from `config.json`.
- Changed: `references/models.md` no longer lists specific model names. Model changes only require editing `config.json`.
- Added: README instructions for switching models and upgrading; this changelog.
- Upgrade note: cards with `requestedModel: gpt-6-astra` need the new name, or the old name restored in `config.json`. If local Codex does not support 6.3, update Codex first or restore the old name.
- Unchanged: the router, usage thresholds and two top-tier entry points.

### v1.0.2 (2026-12-12)

- Added the README section on which version to install.

### v1.0.1 (2026-12-12)

- Rewrote the Chinese introduction, added the English introduction, corrected the sources of inspiration and added the README checker.

### v1.0.0 (2026-12-12)

- First release.
