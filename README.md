# manager-worker-policy

A manager–worker skill for Claude Code and Codex. It turns larger tasks into bounded assignments and checks the delivered files and tests. A small offline router suggests Claude or Codex from task risk and usage levels you provide; it never starts a model. It is intended for delegated work, not ordinary questions or one-step edits.

这是给 Claude Code / Codex 用户的经理与 worker 协作规则，适合需要拆分、派发和复核的任务，不适合普通问答与单步小改。

## 安装

仓库根目录就是 skill 目录。先安装自己要用的 Claude Code 或 Codex；运行路由需要 Node 18+，不需要安装依赖。

Claude Code，Windows PowerShell：

```powershell
git clone https://github.com/rxxldq/manager-worker-policy.git (Join-Path $HOME '.claude/skills/manager-worker-policy')
```

Claude Code，macOS / Linux：

```sh
git clone https://github.com/rxxldq/manager-worker-policy.git ~/.claude/skills/manager-worker-policy
```

Codex，Windows PowerShell：

```powershell
git clone https://github.com/rxxldq/manager-worker-policy.git (Join-Path $HOME '.codex/skills/manager-worker-policy')
```

Codex，macOS / Linux：

```sh
git clone https://github.com/rxxldq/manager-worker-policy.git ~/.codex/skills/manager-worker-policy
```

也可在 GitHub 页面选择 Code → Download ZIP，解压后将文件夹命名为 manager-worker-policy，放到对应 skills 目录。确认该目录内直接包含 SKILL.md，而不是再套一层同名目录。重新打开会话，让宿主加载 skill。

## 怎么用

可以直接对 AI 说：

- “当经理来推进这个任务，先拆成能验收的任务卡，再派给 Codex。”
- “方向还没定，两边各出一份方案；只给另一边我的原话和背景，不给你的草稿。”
- “让另一个模型只读审一下这次改动，按高、中、低列出能解释发生路径的问题。”
- “按额度安排模型：Claude green，Codex yellow；高风险不要降档。”

经理与 worker 的执行规则见 [SKILL.md](SKILL.md)。

在 skill 根目录试跑路由，下面输出来自实际运行。这只判断可派给谁，不会生成示例卡中的文件：

```sh
node scripts/route.cjs examples/card.json --codex green
```

```text
READY codex gpt-6.1-sol | 低/中风险使用首选主力。
```

自己的任务按 [任务卡说明](references/task-card.md) 填写。额度由自己查看后给出；不提供就是 unknown。可用 `--usage usage.json` 输入百分数，用 `--claude` / `--codex` 覆盖某一家的最终档位，加 `--json` 得到结构化结果。HOLD 按 Next 处理；不要把 READY 当成已经调用或验收。

Codex 派发保留 `--sandbox workspace-write`，只读审查用 `--sandbox read-only`；任务正文从标准输入传入。Claude 使用宿主自带子 agent。完整命令和授权边界见 [SKILL.md](SKILL.md)，模型、阈值与退出码见 [模型说明](references/models.md)。

## 灵感来源

感谢数字生命卡兹克的两篇文章：

- 2026-11-23 [《毫无保留地分享一下，我是如何让Claude、GPT和Gemini完美协同的。》](https://mp.weixin.qq.com/s/gwj0xLNHPfToQnQJN7IkMA)：启发了独立出方案时只给原话与背景、不给草稿；纠正一次就改成检查；欠账只减不增；规则文件只写做什么、不做什么。
- 2026-12-10 [《分享一个我自己的Agent调度Skill，让Claude、GPT和Gemini完美协同。》](https://mp.weixin.qq.com/s/DJbTeSLYLn3qVMPA2O_5_g)：启发了审查分高、中、低；说不清怎么发生就不报；最多两轮。对应开源项目为 [agent-cast](https://github.com/KKKKhazix/khazix-skills/tree/main/agent-cast)，使用 MIT 许可。

本项目是独立作品，与原作者无隶属关系。复核卡的改写和第三方许可见 [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md)。

## 读完文章后改了什么

| 以前 | 现在 | 好处 |
|---|---|---|
| 方案：一个经理出方案 | 方向未定的大方案可另取一份独立方案 | 可以对照不同依据，再由经理合并 |
| 复核：默认一轮加定向闭环，没有统一分级 | 三级、两轮上限，只有高挡交付 | 明确问题处理方式和停止点 |
| 纠错：改完就算 | 同一次交付里做成检查、改结构，最后才写规则 | 同类错误有具体拦截措施 |
| 规则文件：混着历史和通知 | 只写规则，历史移到变更记录 | 常驻规则只保留执行所需内容 |

## 和 agent-cast / 文章做法不一样的地方

| 方面 | 文章与 agent-cast | 本项目 |
|---|---|---|
| 调用方式 | agent-cast 用 cast.py 直接调用本机多种 AI 工具 | 不启动模型，只给规则、任务卡和派发判断 |
| 小活 | 文章里主助手把小需求自己做 | 经理默认不亲自实施，小改合批交原 worker |
| 选谁来做 | agent-cast 按场景默认找谁，可随时改 | 按风险和两家额度档位决定，高风险不降档 |
| 顶档模型 | 文章里派给 Codex 写代码时固定用顶档模型（GPT-6.2 Astra），审查用 Sol | 默认关闭，只留两个入口 |
| 支持范围 | agent-cast 内置识别 15 个工具 | 路由脚本只覆盖 Claude 和 Codex；规则和模板本身可用于其他工具 |

另外，信息不足或所选供应商额度未知时，路由脚本会 HOLD 并说明下一步，不猜。

想要一句话就能叫起其他 AI，用 agent-cast 更合适，两者可以一起用。

## 限制

- 脚本只检查任务卡结构、入口字段和额度档位，不理解任务内容，也拦不住手工绕过。经理仍须核实风险、能力、证据和候选哈希。
- 额度要自己提供；脚本不读取账户凭据、不联网、不自动更新额度或记录状态。它不持久化顶档调用次数，也不验证脚本路径。授权由用户与宿主控制。
- 模型名会过时。默认名称来自作者 2026 年 12 月的设置，不代表自己的宿主支持这些模型；派发前要核对。
- 没有做过对照实验，不声称能省多少 token 或提升多少质量。
- 由自用策略整理而来。公开版路由脚本按同一规则重写，是需要显式输入额度的精简版。
- READY 只表示可派发，实际模型调用、文件修改、发布等由宿主执行；此 skill 不增加推送、发布、花钱或删除权限。

## 自定义

修改 [config.json](config.json) 中的四个模型名、低/中风险 workerPreference、高风险 highRiskWorker 和 thresholds。模型与推理强度分开选择；两个顶档入口、额度回落阈值及切换底线见 [模型说明](references/models.md)。

测试命令：

```sh
node --test scripts/test-route.cjs
```

规则见 [policy.md](references/policy.md)，独立方案模板见 [plan-card.md](references/plan-card.md)，复核模板见 [review-card.md](references/review-card.md)。

## 协议

MIT，完整许可文字见 [LICENSE](LICENSE)；第三方声明见 [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md)。
