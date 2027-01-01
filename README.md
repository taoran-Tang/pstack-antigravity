# pstack-antigravity

这个仓库是 [cursor/plugins/pstack](https://github.com/cursor/plugins/tree/main/pstack)（v0.15.51，作者 Lauren Tan / [@poteto](https://x.com/poteto)，MIT 协议）的 **Google Antigravity 适配版**，同时可以通过对照表在 zcode、Codex、dsh、Trae、Qoder 里使用。

原版 `pstack` 是给 Cursor 写的插件，直接搬到别的客户端里会有不少地方对不上（工具名、子 Agent 配置、模型名、目录路径都不一样）。这里以 Antigravity 为基准，把这些差异逐一改过来了，并把插件简介、推荐提示词、60 个技能描述和 2 个智能体描述都换成了直白的中文。

技能正文只有一份，用的是 Antigravity 的工具名。zcode、Codex、dsh、Trae、Qoder 也能用：每个客户端在 [`docs/harness/`](./docs/harness/) 下有一张对照表，Agent 开工前读自己那张表，把工具名和路径换算过去。

---

## 这套东西是干什么的？

平时让 AI 写代码，最头疼的通常不是它不会写，而是下面这几种毛病：

- 还没看懂项目结构就开始改代码，改到一半方向全歪；
- 修 Bug 只会往外面套 `try-catch` 和空判，根本没找第一次出错的地方；
- 一口气堆出几百行代码和一堆废话注释，事后自己都不想看；
- 跑完一个“编译通过”，就敢直接告诉你“修好了”，根本没验证真实行为。

`pstack` 干的事情很直接：**把有经验的工程师平时干活的那套规矩，拆成可按需加载的流程和子任务规范**。

装上以后，它不会一股脑把几十份长文档全塞进对话里。你平时只管提需求，到了需要干细活的时候再喊 `poteto-mode`（或者某个具体技能）。它会先看清目标、挑一套对应的做事步骤（Playbook）写进待办清单、该派子 Agent 就派、该隔离工作区就隔离，最后拿运行结果、测试输出或 diff 说话。

里面具体装了 4 样东西：

- **60 个技能（Skills）**：36 个工作流技能 + 24 条工程原则（按需加载，不平时占上下文）。
- **22 个剧本（Playbooks）**：藏在 `poteto-mode` 里，按任务类型直接套用步骤，比如修 Bug、做功能、重构、排查慢请求、清理 worktree、提 PR 等。
- **2 个专用子智能体（Agents）**：
  - `poteto-agent`：执行期间派出去干活的委托子 Agent，开工前会先通读 `poteto-mode` 和原则索引，避免越写越飘。
  - `comment-sicko`：专门挑刺的注释审查员，只干一件事——删掉多余废话注释，把靠注释遮丑的地方标出来提示重构。
- **一组客户端对照表**：[`docs/harness/`](./docs/harness/)。`antigravity.md` 记录原版 Cursor 写法怎么对应到 Antigravity；`zcode.md`、`codex.md`、`dsh.md`、`trae.md`、`qoder.md` 让同一套技能也能在这五个客户端里跑。

---

## 安装

### 在 Antigravity 里全局安装（所有项目都能用，推荐）

```bash
git clone https://github.com/taoran-Tang/pstack-antigravity.git ~/.gemini/config/plugins/pstack
```

### 在 Antigravity 里工作区安装（只在当前项目生效）

```bash
git clone https://github.com/taoran-Tang/pstack-antigravity.git .agents/plugins/pstack
```

装好后 Antigravity 会自动发现，可以在“自定义 / 插件”页面看到 `pstack`（已包含 60 个技能和 2 个智能体）。之后想拉最新改动：

```bash
git -C ~/.gemini/config/plugins/pstack pull
```

### 在 zcode、Codex、dsh、Trae、Qoder 里安装

zcode、Codex、dsh、Trae 默认都会读取 `~/.agents/skills/`。把技能逐个软链过去，一份技能四家共用：

```bash
git clone https://github.com/taoran-Tang/pstack-antigravity.git ~/pstack
mkdir -p ~/.agents/skills
for d in ~/pstack/skills/*/; do
  ln -sfn "$(cd "$d" && pwd)" ~/.agents/skills/"$(basename "$d")"
done
```

以后更新只需要在 `~/pstack` 里 `git pull`，软链不用重建。Qoder 的技能目录是 `~/.qoder-cn/skills/`，把上面循环里的目标目录换成它再执行一次（国际版 Qoder 用 `~/.qoder/skills/`）。如果 `~/.agents/skills/` 下已经有同名的技能目录，软链会被建在那个目录里面而不是替换它，安装前先确认没有重名。各家还有几处差异，细节见各自的对照表：

| 客户端 | 对照表 | 需要额外做的事 |
| --- | --- | --- |
| zcode | [`zcode.md`](./docs/harness/zcode.md) | 想用 `poteto-agent` 和 `comment-sicko` 这两个子智能体，要把 `agents/` 下的两个文件复制到 `~/.zcode/agents/`，并按对照表改头信息 |
| Codex | [`codex.md`](./docs/harness/codex.md) | 子 Agent 是实验功能，要在 `~/.codex/config.toml` 里开启 `multi_agent`；调用时写 `$poteto-mode`。官方文档说多 Agent 目前只在 Codex CLI 里提供，桌面端先确认工具列表里有没有 `spawn_agent` |
| dsh | [`dsh.md`](./docs/harness/dsh.md) | 不需要额外配置，两个子智能体的角色说明会写在派活的任务里 |
| Trae | [`trae.md`](./docs/harness/trae.md) | 不需要额外配置。Trae 的子智能体不能再派子智能体，所有派活都由主 Agent 完成 |
| Qoder | [`qoder.md`](./docs/harness/qoder.md) | 想用 `poteto-agent` 和 `comment-sicko` 这两个子智能体，要把 `agents/` 下的两个文件复制到 `~/.qoder-cn/agents/`，按对照表改头信息，然后执行 `/agents reload` |

---

## 上手用法

### 第一步：配一下模型档位（可选，做一次就行）

在对话里直接说：

```text
帮我用 setup-pstack 配置这台电脑的模型档位
```

它会让你选一个预算档位，然后写入 `~/.gemini/config/rules/pstack-models.md`：

- `balanced`（默认）：单角色统一用 `inherit`（跟着当前对话选的模型走）；并行评审用 `inherit, pro, flash`。
- `large`：写代码、修 Bug、重构、评审等主力角色切到 `pro`。
- `small`：批量干活的 worker 用 `flash`，省额度也更快。

不跑这一步也没关系，默认全部走 `inherit`。在其他客户端里，模型配置的写法见各自对照表的 Models and setup-pstack 一节。

### 第二步：平时干活就用 `poteto-mode`

不用背技能名字，直接把**你要什么结果**和**怎么算做完**说清楚就行：

```text
用 poteto-mode 排查并修复登录态隔几分钟就掉线的问题，先复现定位根因，修完跑验证给我看。
```

```text
用 poteto-mode 给导出接口加分页 CSV 导出，先定数据结构和边界，写好测试再跑一遍证明能用。
```

```text
用 poteto-mode 重构 OrderService 的状态流转，对外行为别变，跑现有单测确认。
```

```text
用 poteto-mode 规划把旧鉴权迁到新 SDK 的分阶段方案，先出计划，别动代码。
```

调用方式随客户端不同：Antigravity 和 zcode 里直接在对话里说要使用 `poteto-mode`，Codex 里写 `$poteto-mode`，dsh、Trae、Qoder 里写 `/poteto-mode`。

想让某个项目长期按这个习惯干活，可以在项目根目录的 `AGENTS.md` 或 `GEMINI.md` 里加一句：非平凡的开发和排查任务优先走 `poteto-mode`。

---

## 常用的技能清单

大部分时候靠 `poteto-mode` 自动调用就够了。如果你想单独拎出来用，下面这些最顺手：

### 查清代码和背景

| 技能 | 干什么用 |
| --- | --- |
| `how` | 梳理某个模块怎么跑、代码应该放哪一层（只讲现状，不猜动机） |
| `why` | 翻 git 提交和讨论记录，查清某段代码当初为什么这么写 |
| `teach` | 把 `how` 和 `why` 串起来，用白话带图表把一个改动或模块讲懂 |
| `recall` | 从最近聊天记录和现状里把做到一半的上下文捡回来 |
| `ketchup` | 快速总结上次你说话之后这段对话改了什么、还有什么等你拍板 |
| `ketchup-video` | 同上，额外做成一段带字幕的幻灯片短视频 |

### 写代码前的梳理和并行干活

| 技能 | 干什么用 |
| --- | --- |
| `in-your-own-words` | 开工前先让 Agent 用白话复述它理解到的目标，确认没听偏 |
| `sharpen` | 先帮你把模糊需求改得更扎实（补上该看的材料、方法和验证标准），不直接开工 |
| `reframe` | 你自己也说不清想要啥时，帮你翻成准确的行业术语并重写需求 |
| `architect` | 写跨边界代码前，先把类型、函数签名和模块边界定清楚 |
| `arena` | 派几个子 Agent 各写一版方案，挑最好的底子再把别的亮点合进来 |
| `swarm` | 并行派一堆子 Agent 分片扫模块或同题竞速，最后汇总成一份报告 |
| `figure-it-out` | 现有剧本都不太贴合的大迁移或长任务，先设计一套可核查的执行方案 |

### 审查、清理和验证

| 技能 | 干什么用 |
| --- | --- |
| `interrogate` | 派子 Agent 当“挑刺官”对改动做对抗审查，只保留真能跑出问题的缺陷 |
| `blast-radius` | 动了很小一块代码，但担心连带搞坏别处时，排查影响范围并用运行结果证明安全 |
| `no-comments` | 叫 `comment-sicko` 清理多余废话注释，把该重构的地方标出来 |
| `tdd` | 有现成低成本本地测试时，先写失败测试再修 |
| `benchmark-checklist` | 汇报性能数字之前，先检查瓶颈、参数、报错和可重复性，防止测了个寂寞 |
| `create-verification-skill` | 给项目生成一个 `.agents/skills/verify-*/` 技能，教 Agent 像真用户一样验证应用 |
| `maintain-verification-skill` | 定期核对项目里的 `verify-*` 技能，别让它跟代码脱节 |
| `create-formal-verification-skill` | 针对并发、重试、状态机这类单测很难兜住的地方，生成形式化验证技能 |
| `maintain-formal-verification-skill` | 代码改完后同步形式化验证模型，判断失败是模型过时还是代码真有 Bug |
| `statechart` | 把 TLA+ 模型或 Lean 4 证明画成 Mermaid 图，直接标出最短出错路径或漏证的地方 |

### 写作、复盘与收尾

| 技能 | 干什么用 |
| --- | --- |
| `unslop` | 删掉文字里的 AI 腔和废话 |
| `bro` | 觉得上一条回复太绕时，让它用大白话重说一遍 |
| `technical-writing` | 写 README、RFC、PR 描述和提交信息时的文档规范 |
| `no-prose` | 瘦身给 Agent 看的规则和文档，能用类型/Lint/测试管住的就别写长文 |
| `show-me-your-work` | 长任务里用 TSV 按行记录每步决策、原因、证据和结果，方便事后翻账 |
| `reflect` | 干完一票后复盘踩坑，把经验沉淀成对现有技能的修改 |
| `correct` | 针对 Agent 反复犯的错，优先用架构、类型、Lint、测试从根上拦住 |
| `automate-me` | 扫你自己的工作习惯，生成属于你自己的 `-mode` 技能 |
| `typescript-best-practices` | 读写 `.ts` / `.tsx` 时的 TypeScript 规范 |
| `poteto-help` | 不知道当前情况该用哪个技能时问它 |

*(注：`make-bot-ui` 依赖 Cursor 专属的 Automations webhook，Antigravity 里默认跳过，只是作为参考保留。)*

---

## 22 个内置剧本（Playbooks）

不用自己手动找文件，`poteto-mode` 会按任务自动挑：

- **查问题**：`investigation`（只读调研）、`bug-fix`（复现修 Bug）、`perf-issue`（查性能瓶颈）、`hillclimb`（盯一个指标反复试错优化）、`runtime-forensics`（查泄漏/空转/闪烁）、`trace-forensics`（看 profile/trace/快照）
- **写代码与设计**：`feature`（做功能）、`refactoring`（保行为重构）、`prototype`（做临时原型对比）、`visual-parity`（UI 像素级对齐）
- **协作与长任务**：`multi-phase-plan`（分阶段方案）、`autonomous-run`（一路做到完成）、`autopilot-full` / `autopilot-stack`（批量推 PR）、`session-pickup`（接手旧进度）、`pause-safely`（安全暂停）
- **交付与工具**：`opening-a-pr`（整理提交开 PR）、`babysit`（盯 PR 评论和 CI）、`shipping`（独立验证后按顺序合入）、`worktree-cleanup`（清理废弃 worktree）、`authoring-a-skill`（写技能）、`eval`（盲测技能效果）

---

## 24 条工程原则

这些原则都以独立的 `principle-*` 技能存着，`poteto-mode` 会按情况读并说明哪条原则影响了决策：

- **做减法与想清楚**：`laziness-protocol`（最小改动、能删就删）、`subtract-before-you-add`（先清垃圾再加东西）、`foundational-thinking`（先定数据结构）、`redesign-from-first-principles`（从头理顺而不是硬打补丁）、`minimize-reader-load`（少绕几层）、`outcome-oriented-execution`（迁移时少留过渡包袱）、`experience-first`（体验优先）、`exhaust-the-design-space`（没先例先做原型比一比）、`build-the-lever`（能写脚本做的别纯手工干）、`attack-the-premise`（连栽两次就先怀疑前提）
- **架构与边界**：`model-the-domain`（用数据结构/状态机替代乱七八糟的 if-else）、`boundary-discipline`（校验放边界，内部信类型）、`type-system-discipline`（让非法状态写不出来）、`make-operations-idempotent`（重复跑结果一致）、`migrate-callers-then-delete-legacy-apis`（迁完调用立刻删旧接口）、`separate-before-serializing-shared-state`（先拆开避免共享，真不行再加锁）
- **验证与协作**：`prove-it-works`（拿真实运行结果说话）、`fix-root-causes`（从第一次出错的地方修）、`sequence-verifiable-units`（拆成能单步验收的小块）、`test-behavior-not-implementation`（测外部行为别测内部细节）、`explain-the-number`（先搞懂数字测的是啥）、`guard-the-context-window`（脏活丢给子 Agent）、`never-block-on-the-human`（可逆小事别老停下来问）、`encode-lessons-in-structure`（重复提醒第二次就改成 Lint/校验）

---

## 从 Cursor 迁到 Antigravity 改了什么

完整映射表见 [`docs/harness/antigravity.md`](./docs/harness/antigravity.md)，主要改动：

| 项 | 原版 Cursor | 现版 Antigravity |
| --- | --- | --- |
| 插件清单 | `.cursor-plugin/plugin.json` | 根目录 `plugin.json`（只保留 Antigravity 认的顶层字段） |
| 技能头信息 | 含 `disable-model-invocation`、`icon`、`color`、`paths` | 只留标准 `name` + `description`，全部改成中文白话 |
| 子智能体 | `agents/*.md`（含 `is_background`、`model`） | 改为 `subagent: true`、`mainAgent: false` + 显式原生 `tools` 列表 |
| 工具名 | `Task` / `AskQuestion` / todolist / `generalPurpose` | `invoke_subagent` / `ask_question` / `update_steps` / `self` & `research` |
| 隔离与后台 | `environment: "cloud"` / `run_in_background: true` | `Workspace: "share"` 或 `"branch"`（`invoke_subagent` 本身就在后台跑） |
| 模型配置 | `~/.cursor/rules/pstack-models.mdc` | `~/.gemini/config/rules/pstack-models.md`（使用 `inherit` / `pro` / `flash` / `flash_lite`） |
| 路径与日志 | `.cursor/skills/`、`~/.cursor/projects/.../agent-transcripts/` | `.agents/skills/`、`~/.gemini/antigravity/brain/<conversation-id>/.system_generated/logs/transcript.jsonl` |

### 没法直接搬过来的 Cursor 专属功能

遇到下面这些能力时，流程会打一行 `Skipped in Antigravity: ...` 并继续往下走，不会卡死：

- **Cursor Automations**（`update_state` routine、`api2.cursor.sh` webhook、`SendToUser`、`make-bot-ui`）
- **Cursor Bugbot**（不过 PR 上已有的 Bot 评论依然能用 `gh` CLI 正常读和处理）
- **Cursor Custom Mode**（`Option+Enter` 常驻模式开关；在 Antigravity 里用 `AGENTS.md` / `GEMINI.md` 约定，或者每个任务开头喊 `poteto-mode`）
- **`cursor-team-kit`**（`/deslop`、`control-ui`、`control-cli`；UI 验证改用 `browser` 子 Agent 或 `create-verification-skill` 生成的本地技能）
- **跨厂商具体模型 slug**（如 `claude-opus-5-5-xhigh-fast`、`gemini-4-neon-xhigh`；Antigravity 里统一走 `inherit` / `pro` / `flash` / `flash_lite` 档位）

---

## 新增一个客户端

技能正文不用改，只需要新增一份对照表：

1. 把 [`docs/harness/_template.md`](./docs/harness/_template.md) 复制成 `docs/harness/<客户端名>.md`，名字用小写，要和 Agent 对自己运行环境的叫法一致。
2. 依据该客户端自己的文档填完各张表，拿不准的地方写明“会话里有则用”。
3. 在本 README 的安装表格里补一行。

`poteto-mode` 和 `worker.md` 已经要求每个 Agent 开工前读自己所在客户端的对照表，子 Agent 也会通过 `worker.md` 继承这条规则，所以不需要再改其他文件。

有三种情况要多做一步：

- **客户端不读 `~/.agents/skills/`**：技能要装到它读取的目录，并在对照表的 Paths 一行写明。
- **子智能体要用专门的定义文件**：例如 Codex 的角色是 TOML 文件。写法放在对照表的 Agents 一节，文件要单独建一次。
- **客户端缺某个机制，或者模型按表换算不可靠**：缺机制时在对照表里写明降级方式；换算不可靠说明对照表方案对它不适用，需要单独生成一份改写好工具名的技能。

---

## 目录结构

```text
pstack-antigravity/
├── plugin.json                    # Antigravity 插件清单（中文简介 + 推荐提示词）
├── assets/logo.png                # 插件图标
├── agents/
│   ├── poteto-agent.md            # poteto-mode 委托子 Agent
│   └── comment-sicko.md           # 废话注释审查子 Agent
├── docs/
│   ├── harness/                   # 各客户端的对照表
│   │   ├── antigravity.md         # Cursor → Antigravity 映射表
│   │   ├── zcode.md、codex.md、dsh.md、trae.md、qoder.md  # 在其他客户端里怎么换算工具名和路径
│   │   ├── _template.md           # 新增客户端时照着填的模板
│   │   └── claude-code.md         # 上游自带的 Claude Code 映射表
│   └── guide/                     # 原版英文使用指南
├── skills/                        # 60 个技能（含 22 个 playbooks 与 24 条 principles）
├── automations/                   # 上游参考（Cursor Automations 部分默认跳过）
├── LICENSE                        # MIT License
└── README.md
```

---

## 致谢与协议

- 原项目：[cursor/plugins/tree/main/pstack](https://github.com/cursor/plugins/tree/main/pstack)（Lauren Tan / [@poteto](https://x.com/poteto)）
- 协议：沿用原仓库 [MIT License](./LICENSE)
