# manager-worker-policy

[English](README.en.md)

给 Claude Code 和 Codex 用的经理与 worker 协作 skill。大任务先拆成任务卡，派给合适的模型，最后按实际文件和测试验收。适合需要拆分、派发和复核的任务。普通问答和单步小改用不上。

## 选哪个版本

本项目有两个独立的 skill，装一个就行。

- 在 Claude Code 或 Codex 里用，一家或两家都行：装这个仓库。
- 在 [Nimbalyst](https://nimbalyst.com/) 里用：装 [Nimbalyst 版](https://github.com/rxxldq/manager-worker-policy-nimbalyst)。它要求先装好 Nimbalyst。

二选一，不用两个都装。

## 能做什么

- 把大任务拆成任务卡，写清目标、输入、输出、验收和停止条件。
- 按任务风险和你填的额度档位，建议派给 Claude 还是 Codex。高风险不降档。
- 两家都用或只用一家都行。只用一家时，同一家里的轻档、主力、顶档按风险分工。
- 方向没定时，另取一份独立方案。只给对方你的原话和背景，不给经理草稿。
- 让另一个模型只读复核。问题分高、中、低三级，最多两轮，只有“高”会挡住交付。
- 同类错误改成检查或改结构，旧账只减不增，规则文件只写做什么、不做什么。
- 带一个离线路由脚本。它不联网，不启动模型。

## 安装

仓库根目录就是 skill 目录。先装好自己要用的 Claude Code 或 Codex。运行路由需要 Node 18+，不需要安装依赖。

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

不用 git 的话，可以到 [最新 release](https://github.com/rxxldq/manager-worker-policy/releases/latest) 下载，或在 GitHub 页面选择 Code → Download ZIP。解压后把文件夹命名为 manager-worker-policy，放进对应的 skills 目录。确认该目录里直接有 SKILL.md，没有多套一层同名目录。最后重新打开会话，让宿主加载 skill。

## 什么时候启用

分工只用在够大的任务上。普通聊天、问答和单步小改不启用，也不问。先读 `config.local.json` 的 `start`，缺了就读 `config.json`。这个设置决定大任务怎么启用：

- `ask`：默认，没写也按它。遇到够大的任务，问一次“这个任务按分工做，还是我直接做？”，同一段对话只问一次。
- `auto`：直接按分工做，开头用一句话告诉你，随时可以说“直接做”退出。
- `manual`：只有你点名才启用，比如说“按分工做”或“当经理来推进”。

想自动启用，在 skill 根目录的 `config.local.json` 写 `{"start":"auto"}`。文件没有就新建，已有就只改这一项。你当次说的话优先于设置：说“按分工做”就启用且不再问，说“直接做”或“这次不用分工”，本段对话就不启用。

它不会改你的回答风格，也不会覆盖你已有的 CLAUDE.md、AGENTS.md、项目规则和权限。有冲突时按你的。

## 只用一个也行

默认两家都用。只用 Codex 时，把下面的内容写进 `config.local.json`。已有其他设置时只改 `use`。

```json
{"use": "codex"}
```

`use` 可填 `both`、`claude`、`codex`。两个文件都没有这一项时，经理会问你用哪几家，再写进 `config.local.json`；写了就不再问，两家都用也可以写 `"use": "both"`。改成单家后：

- 路由只看这一家的额度和模型。另一家的模型名可以不填，`workerPreference` 和 `highRiskWorker` 不再起作用。
- 你当前会话里的模型当经理，只规划、派发、验收。干活的是同一家的别的模型。
- 复核和独立方案也换同一家的另一个模型。没有别的模型可用时才让同一模型复核，汇报里会写明。
- 任务卡的 `manager` 可以省略，写成另一家会 HOLD。

按风险用到的配置项，把 `<家>` 换成 `claude` 或 `codex`：

| 风险 | 用的档位 | 配置项 |
|---|---|---|
| 低风险的机械、实施任务 | 轻档 | `providers.<家>.light`，没填就用主力 |
| 中风险，以及低风险的规划、复核 | 主力 | `providers.<家>.main` |
| 高风险 | 顶档，不降档，不需要顶档入口证据 | `providers.<家>.top` |

例一，只用 Codex。把 `use` 改成 `codex`，只需要给 Codex 的额度。下面是 2026-12-28 的实际输出，模型名随本机列表变化。

```sh
node scripts/route.cjs examples/card.json --codex green
```

```text
READY codex gpt-6-luna | 单家模式（use=codex）：低风险的机械或实施任务使用轻档。
```

不给额度时，输出只提这一家：

```sh
node scripts/route.cjs examples/card.json
```

```text
HOLD NO_WORKER_AVAILABLE: codex 额度为 unknown，暂停新模型任务。 Next: 请用户查看 codex 额度后加 --codex green|yellow|red，或提供有效 --usage 文件。
```

例二，只用 Claude。个人设置写 `{"use":"claude"}`，只需要给 Claude 的额度：

```sh
node scripts/route.cjs examples/card.json --claude green
```

```text
READY claude haiku | 单家模式（use=claude）：低风险的机械或实施任务使用轻档。
```

## 按用量选主力

两家都用时，低、中风险任务派给哪一家由偏好决定，默认 `auto`。直接对 AI 说下面的话就行，经理会写进 `config.local.json`。

| 说法 | 设置值 | 怎么选 |
|---|---|---|
| 尽量多用 Codex | `codex` | Codex 为 green 或 yellow 就用它，red 或 unknown 时用另一家 |
| 尽量多用 Claude | `claude` | Claude 为 green 或 yellow 就用它，red 或 unknown 时用另一家 |
| 根据用量调整 | `auto` | 先选 green，再选 yellow。两家同档时，取预计到 7 天窗口重置时用到较少的一家。相差不到 10 点或数据不足用 Codex |

也可以自己在 `config.local.json` 里写：

```json
{"workerPreference": "claude"}
```

只管一个任务时，说“这个任务用 Claude”，经理在任务卡里写 `"providerPreference": "claude"`，它盖过全局设置。高风险任务、指定模型、顶档、既有脚本和只用一家时，偏好不起作用。

两边订阅大小可以不同。预计值等于已用百分比加上每天消耗的百分点乘剩余天数，每一家只按自己的百分比和速度算。脚本不比较绝对用量，也没有订阅倍数表。近 7 天的记录跨度满 2 天时按记录算速度（重置时间相差超过 1 天才算换了窗口；同一窗口内只累计超过已见最高值的部分）；否则本周窗口已过 1 天时，用已用百分比除以已过天数；再不够就是数据不足。换订阅后 `plan` 跟着改，之前的记录不再用来算速度。新记录满 2 天前，仍按本周已用百分比除以已过天数估算，其中包含换订阅前的用量。

预测要在 `--usage` 文件里多填两个可选字段：

```json
{
  "claude": {"h5": 35, "d7": 40, "d7ResetsAt": "2026-12-31T08:00:00+08:00", "plan": "max-20x"},
  "codex": {"h5": 20, "d7": 30, "d7ResetsAt": 1798704000, "plan": "plus"}
}
```

`d7ResetsAt` 是 7 天窗口的重置时间，写带时区的 ISO 字符串或 epoch 秒。`plan` 是订阅等级短文字，限 1 到 40 个字母、数字、`_`、`.`、`-`。不填或写得不合规时只是没有预测数据，档位照常判断。按当前时间 `d7ResetsAt` 已过去超过 5 分钟时，这一家也没有预测数据。

每次把刚查到的数写进 usage 文件，两家一起更新。脚本把文件修改时间当作读数时间，同一份文件反复用不会重复记录。带 `--usage` 运行时，脚本在 skill 根目录的 `usage-history.jsonl` 追加一条，只含读数时间和每家的 `d7`、`d7ResetsAt`、`plan`，不含任务内容、路径或账号。保留 14 天，最多 2000 行，Git 忽略它。删掉这个文件就清空历史。用 `--claude` / `--codex` 手动指定档位的那一家不记录，也没有预测数据。

## 怎么用

可以直接对 AI 说：

- “当经理来推进这个任务，先拆成能验收的任务卡，再派给 Codex。”
- “方向还没定，两边各出一份方案；只给另一边我的原话和背景，不给你的草稿。”
- “让另一个模型只读审一下这次改动，按高、中、低列出能解释发生路径的问题。”
- “按额度安排模型：Claude green，Codex yellow；高风险不要降档。”

经理与 worker 的执行规则在 [SKILL.md](SKILL.md)。

在 skill 根目录试跑路由。下面是 2026-12-28 用默认配置跑出的实际结果。当天主力是 `gpt-6.2-sol`，顶档是 `gpt-6.3-astra`，轻档是 `gpt-6-luna`。名字随本机列表变化。它只判断可以派给谁，不会生成示例卡里的文件：

```sh
node scripts/route.cjs examples/card.json --codex green
```

```text
READY codex gpt-6.2-sol | 低/中风险使用主力。用量偏好 auto：Codex 为 green，Claude 为 unknown，用 Codex。
```

自己的任务按 [任务卡说明](references/task-card.md) 填写。

- 额度自己查看后给出。不提供就是 unknown。
- `--usage usage.json` 输入百分数。
- `--claude` / `--codex` 覆盖某一家的最终档位。
- `--json` 得到结构化结果。
- HOLD 按 Next 处理。
- READY 只表示可以派发，不表示已经调用或验收。

Codex 派发保留 `--sandbox workspace-write`，只读审查用 `--sandbox read-only`，任务正文从标准输入传入。Claude 使用宿主自带的子 agent。完整命令和授权边界见 [SKILL.md](SKILL.md)。模型、阈值与退出码见 [模型说明](references/models.md)。

## 换新模型

默认按系列自动选本机列表里版本号最高的可见模型。Codex 更新本机列表后，下次路由就会用新版本，同一任务中途不换。通常什么都不用改。在 skill 根目录查看各档会用什么，以及列表里还有哪些模型：

```sh
node scripts/route.cjs --models
```

要固定 Codex 主力，在 `config.local.json` 里写确切名字：

```json
{"providers": {"codex": {"main": "gpt-6.1-sol"}}}
```

删掉这一项就恢复默认。出现全新系列时，把 `latest:` 后面改成新系列名，只用小写字母和数字。默认主力、顶档、轻档分别是 `latest:sol`、`latest:astra`、`latest:luna`。每个位置只填一个名字，没有备用列表。启用的名字不能含空白，解析前后都不能重复。

任务卡的 `requestedModel` 可填配置原值或解析出的名字。自动主力和轻档按原名派发同系列仍可见的旧版。自动顶档只用最新一代。指定旧版会返回 `HOLD MODEL_UNSUPPORTED`。要用旧版，在 `config.local.json` 的 `providers.codex.top` 写确切名字。Claude 用 `sonnet`、`opus` 等别名跟随宿主。经理模型在宿主里单独选。

### 从旧版升级

用 git 安装且改过 `config.json` 的，先把它备份到 skill 目录外，再运行 `git restore config.json`。运行 `git pull` 后，对照备份，把个人改动写进同目录的 `config.local.json`。以后升级直接拉取即可。想自动选最新，就别抄回旧的 Codex 名字。

用 zip 安装的，先备份旧设置，覆盖时保留 `config.local.json`。旧的个人改动也写进这个文件。升级后运行 `node scripts/route.cjs --models` 查看结果。

## 灵感来源

纠错和精简规则这两块，思路来自 Lauren Tan（网名 poteto）：

- 演讲 [All Code Is Slop (Except Mine)](https://www.youtube.com/watch?v=O_zcc6Xl12g)，AI Engineer，2026-11-14。
- 开源插件 [pstack](https://github.com/cursor/plugins/tree/main/pstack)，MIT 许可。

pstack 里有三个 skill 和本项目相关：

- [/correct](https://github.com/cursor/plugins/blob/main/pstack/skills/correct/SKILL.md)：反复犯的错先改架构，再靠类型和 lint，再靠测试，文字规则放最后。问题已经很多时，只拦新增的。已经不会再犯的规则就删掉。对应本项目的“纠错变成检查”“旧账只减不增”“规则文件保持精简”。
- [/arena](https://github.com/cursor/plugins/blob/main/pstack/skills/arena/SKILL.md)：多个候选拿同一份任务各自做，再合并。和本项目的“独立方案”做法相近。
- [/interrogate](https://github.com/cursor/plugins/blob/main/pstack/skills/interrogate/SKILL.md)：审查发现要能跑出来才算数。和本项目的“说不清怎么发生就不报”做法相近。

后两个只是做法相近，没有当作来源。

本项目是独立作品，与 Lauren Tan、Cursor 没有隶属关系。

## 改了什么

| | 以前 | 现在 | 好处 |
|---|---|---|---|
| 方案 | 一个经理出方案 | 方向未定的大方案可另取一份独立方案 | 可以对照不同依据，再由经理合并 |
| 复核 | 默认审一轮，再核对修复，没有统一分级 | 高、中、低三级，最多两轮，只有“高”会挡住交付 | 每条意见怎么处理、什么时候停都有规定 |
| 纠错 | 改完就算 | 同一次交付里做成检查或改结构，最后才写规则 | 同类错误有具体的拦截措施 |
| 规则文件 | 规则、历史和通知混在一起 | 只写规则，历史放进变更记录 | 常驻规则只留执行所需的内容 |

## 和 pstack 的区别

- pstack 是一整套工程 skill，skills 目录下有 60 个，支持 Cursor 和 Claude Code。本项目只有一个 skill，支持 Claude Code 和 Codex。
- pstack 的 /setup-pstack 按角色配置模型和推理预算。本项目按任务风险和你填的额度档位（green、yellow、red、unknown）建议派给 Claude 还是 Codex，高风险不降档。
- pstack 的 playbook 直接带着 agent 干活、写代码、开 PR。本项目只给规则、任务卡和派发建议，不启动模型。
- 本项目里经理默认不亲自写，只拆任务、派发和验收。审查分高、中、低三级，最多两轮，只有“高”会挡住交付。

想要一整套工程流程，让 agent 直接写代码、开 PR，选 pstack。只需要拆任务、派发建议和验收规则，用本项目。

## 限制

- 脚本只检查任务卡结构、入口字段和额度档位。它不理解任务内容，拦不住手工绕过。风险、能力、证据和待审文件的哈希仍由经理核实。
- 额度仍要你或 AI 提供，脚本不会自己读取账号额度。
- `auto` 的预测按最近的消耗速度估算，用法突变时会不准。
- 路由脚本不联网，不启动 Codex。查模型时只取本机 `$CODEX_HOME/models_cache.json`（默认 `~/.codex/models_cache.json`）中 `models[]` 的 `slug` 和 `visibility`，不使用凭据或 `identity`，只保存上面说的额度历史，顶档模型用过几次要自己记。脚本路径也不验证。授权由用户和宿主控制。
- 信息不足或所选供应商额度未知时，脚本给出 HOLD 和下一步，不猜。
- 路由脚本只覆盖 Claude 和 Codex。规则和模板可以拿去给其他工具用。
- 自动选择依赖 Codex 的本机列表，文件格式没有公开承诺。格式变化时，依赖这一档的任务会返回 `HOLD MODEL_LIST_UNAVAILABLE`。运行一次 `codex debug models` 让 Codex 更新列表后重跑，仍缺就更新 Codex 或固定名字。
- 列表里有模型，账号也可能无权调用。新版的价格和额度消耗可能不同。自动选择只比较版本号，不评估质量。
- 没做过对照实验，不声称能省多少 token 或提升多少质量。
- 由自用策略整理而来。公开版路由脚本按同一规则重写，是需要显式输入额度的精简版。
- READY 只表示可派发。模型调用、文件修改、发布由宿主执行。本 skill 不增加推送、发布、花钱或删除的权限。

## 自定义与测试

在 `config.local.json` 里只写想改的项。默认值见 [config.json](config.json)。`providers` 按家和档位合并，`thresholds` 按组和窗口合并，其他顶层设置整项覆盖。`null` 会参与校验。Git 忽略个人文件。例如，低/中风险优先用 Claude，把 5 小时窗口的 yellow 阈值改为 65%：

```json
{
  "workerPreference": "claude",
  "thresholds": {"yellow": {"h5": 65}}
}
```

模型与推理强度分开选择。两个顶档入口、额度回落阈值和切换底线见 [模型说明](references/models.md)。换模型的步骤见 [换新模型](#换新模型)。

测试路由脚本：

```sh
node --test scripts/test-route.cjs
```

检查两份 README 的禁用句式和相对链接：

```sh
node scripts/check-readme.cjs
```

规则见 [policy.md](references/policy.md)，独立方案模板见 [plan-card.md](references/plan-card.md)，复核模板见 [review-card.md](references/review-card.md)。

更新记录见 [CHANGELOG.md](CHANGELOG.md)。

## 协议

MIT，许可全文见 [LICENSE](LICENSE)。复核卡模板改写自 agent-cast（MIT，https://github.com/KKKKhazix/khazix-skills/tree/main/agent-cast），许可全文见 [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md)。
