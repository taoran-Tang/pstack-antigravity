# pstack-antigravity

> Adapted from [`cursor/plugins/pstack`](https://github.com/cursor/plugins/tree/main/pstack) (v0.15.51, MIT License, created by **Lauren Tan / @poteto**) so the full suite of skills, playbooks, subagents, and engineering principles works natively inside **Google Antigravity**.

**pstack** 是一套面向严肃软件工程的 Agent 技能、剧本（Playbooks）、子 Agent 与工程原则集合。本仓库将其从 Cursor 插件规范完整适配到了 **Antigravity 插件规范**，保留了全部 **60 个 Skills**、**22 个 Playbooks**、**24 条工程原则** 和 **2 个专用子 Agent**（`poteto-agent`、`comment-sicko`）。

---

## 核心改动说明（Cursor → Antigravity）

完整的映射表见 [`docs/harness/antigravity.md`](./docs/harness/antigravity.md)，核心调整如下：

| 维度 | 上游 Cursor | Antigravity 适配版 |
| --- | --- | --- |
| 插件清单 | `.cursor-plugin/plugin.json` + 扩展字段 | 根目录 `plugin.json`（仅保留 Antigravity 支持的顶层字段） |
| 技能 Frontmatter | 含 `disable-model-invocation`、`icon`、`color`、`paths` | 精简为标准 `name` + `description`（配合渐进式披露按需加载） |
| 子 Agent 定义 | `agents/*.md`（含 `is_background`、`model`） | 改为 `subagent: true`、`mainAgent: false` + 显式原生 `tools` 列表 |
| 工具映射 | `Task` / `AskQuestion` / todolist / `generalPurpose` | `invoke_subagent` / `ask_question` / `update_steps` / `self` & `research` |
| 并行与隔离 | `environment: "cloud"` / `run_in_background: true` | `Workspace: "share"` / `"branch"`（`invoke_subagent` 默认后台运行并自动唤醒） |
| 模型配置 | `~/.cursor/rules/pstack-models.mdc`（Cursor 模型 slug） | `~/.gemini/config/rules/pstack-models.md`（映射为 `inherit` / `pro` / `flash` / `flash_lite`） |
| 技能与日志路径 | `.cursor/skills/`、`~/.cursor/projects/.../agent-transcripts/` | `.agents/skills/`、`~/.gemini/antigravity/brain/<conversation-id>/.system_generated/logs/transcript.jsonl` |

---

## 安装方式

### 方式一：全局安装（推荐，所有项目可用）

```bash
git clone https://github.com/taoran-Tang/pstack-antigravity.git ~/.gemini/config/plugins/pstack
```

### 方式二：工作区级安装（仅当前项目可用）

```bash
git clone https://github.com/taoran-Tang/pstack-antigravity.git .agents/plugins/pstack
```

安装完成后，Antigravity 会自动发现并加载插件（可在 Customizations 页面查看或开关）。

---

## 快速开始

1. **初始化模型与预算档位（一次性）**
   在对话中让 Agent 执行 `setup-pstack`（例如：`运行 setup-pstack 配置 pstack 模型档位`），按提示选择预算（`large` / `balanced` / `small`），会生成全局规则文件：
   ```text
   ~/.gemini/config/rules/pstack-models.md
   ```
2. **用 `poteto-mode` 启动严肃任务**
   直接描述目标和验收标准，例如：
   ```text
   使用 poteto-mode 排查并修复滚动条每隔 750ms 漂移的 Bug，先复现再修，最后拿出运行证据。
   ```
   ```text
   使用 poteto-mode 和 interrogate 审查当前分支的改动。
   ```
3. **可选：查看用法导航**
   不确定用哪个 skill、playbook 或 principle 时，让 Agent 读取并按 `poteto-help` 指引。

---

## 目录结构

```text
pstack-antigravity/
├── plugin.json                    # Antigravity 原生插件清单
├── assets/logo.png                # 插件图标（源自上游）
├── agents/
│   ├── poteto-agent.md            # poteto-mode 专用委托子 Agent
│   └── comment-sicko.md           # 评论清理审查子 Agent
├── docs/
│   ├── harness/antigravity.md     # Cursor → Antigravity 映射规范
│   └── guide/                     # 上游使用指南
├── skills/                        # 全部 60 个技能（含 22 个 playbooks 与 24 条 principles）
├── automations/                   # 上游参考（Cursor Automations 部分在 AGY 跳过）
├── LICENSE                        # MIT License
└── README.md
```

---

## 无法直接等价迁移的 Cursor 专属特性

以下功能属于 Cursor 平台独有，在 Antigravity 中会按 [`docs/harness/antigravity.md`](./docs/harness/antigravity.md) 明确跳过并提示，不会导致流程中断：

- **Cursor Automations**（`update_state` routine、`api2.cursor.sh` webhook、`SendToUser`、`make-bot-ui`）
- **Cursor Bugbot**（GitHub PR 上的 Bot 评论仍可由 `gh` CLI 正常读取与处理）
- **Cursor Custom Mode**（`Option+Enter` 常驻开关）：可在项目 `AGENTS.md` / `GEMINI.md` 中引用，或每个任务开头显式启用 `poteto-mode`
- **`cursor-team-kit`**（`/deslop`、`control-ui`、`control-cli`）：UI 验证改用 Antigravity 的 `browser` 子 Agent 或 `create-verification-skill` 生成的 `.agents/skills/verify-*/`
- **跨厂商模型 slug**（如 `claude-opus-5-5-xhigh-fast`、`gemini-4-neon-xhigh`）：Antigravity 子 Agent 通过 `Model` 层级（`inherit` / `pro` / `flash` / `flash_lite`）调度

---

## 致谢与许可

- 上游项目：[cursor/plugins/tree/main/pstack](https://github.com/cursor/plugins/tree/main/pstack)（作者：Lauren Tan / [@poteto](https://x.com/poteto)）
- 许可证：保留原仓库 [MIT License](./LICENSE)
