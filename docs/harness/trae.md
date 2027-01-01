# pstack in Trae

pstack skills use Antigravity names. In Trae, read this file once per session, then map each Antigravity name in a skill with the tables below. `<pstack>` is the folder that holds `skills/` and `docs/`. If an Antigravity field has no row, drop it and say so. Never pass a field or value the tool schema rejects.

## Tools

| Antigravity | Trae |
| --- | --- |
| `invoke_subagent` | `Agent`, with `subagent_type`, `prompt`, and `description`. |
| `swarm`, `run_workflow` | One `Agent` call per worker in a single turn. |
| `ask_question` | `AskUserQuestion`. |
| `update_steps`, `update_focus` | `TodoWrite`. |
| Run another pstack skill ("the **name** skill") | `Skill` with `<name>` when the skill is in your skill list, otherwise `Read` `<pstack>/skills/<name>/SKILL.md` and follow it. When you tell the user to type it, write `/name`. |
| `run_command` with `rg` or `find` | `Shell` with `rg` or `find`. `Grep` and `Glob` also exist and need no shell. |
| `schedule` tool, `/schedule` | No built-in. Run the loop with `Shell`. |
| `send_message` to a running subagent | `SendMessage` with the agent's id. For a finished one, `Agent` with `resume`. |
| Antigravity `browser` subagent | `Agent` with `subagent_type: "browser_use"`. |
| `Skipped in Antigravity: <step>. <reason>.` | Write `Skipped in Trae: <step>. <reason>.` instead. |

## Subagent fields

| Antigravity | Trae |
| --- | --- |
| `TypeName: "poteto-agent"` | `subagent_type: "general-purpose"`. Trae loads no agent file for this role, so start the brief with "Read `<pstack>/skills/poteto-mode/worker.md`, then `poteto-mode/SKILL.md`, before any work." |
| `TypeName: "self"` | `subagent_type: "general-purpose"`. |
| `TypeName: "research"` | `subagent_type: "Explore"`. It is read-only. |
| `TypeName: "comment-sicko"` | `subagent_type: "general-purpose"`, with the rules of `agents/comment-sicko.md` in the brief. |
| `Workspace: "share"`, `Workspace: "branch"` | No isolation field on `Agent`. Tell the worker to run `git worktree add` first and work there. |
| `Workspace: "inherit"` | Omit. |
| `Model: inherit`, `pro`, `flash`, `flash_lite` | No model field on `Agent`. Omit it. Every role runs on the session model. |
| Background execution | Set `run_in_background: true`. Never poll. |
| A worker that starts its own subagent | Not possible in Trae. A subagent cannot launch subagents, so the lead does all delegation and a worker runs the steps itself. |

## Agents

Trae has no user agent folder that pstack can use. Skip the two agent files and put each role in the brief, as the Subagent fields table says.

## Models and setup-pstack

| Antigravity | Trae |
| --- | --- |
| `~/.gemini/config/rules/pstack-models.md` | `~/.trae-cn/pstack-models.md`. Trae does not load it on its own, so read the file when a step needs a role line. A missing file or line means `inherit`. |
| `setup-pstack` | It only records the chosen budget in that file. Every role runs on the session model, so treat every role line as `inherit`. |

## Paths

| Antigravity | Trae |
| --- | --- |
| `~/.gemini/config/plugins/`, root `plugin.json` | `~/.agents/skills/`, `<repo>/.agents/skills/`, `<repo>/.trae/skills/`, or `~/.trae-cn/skills/`. Trae also loads plugins from `~/.trae-cn/plugins/`, which needs a plugin package rather than a plain clone. |
| `.agents/skills/`, `~/.gemini/config/skills/` | `.agents/skills/`, `.trae/skills/` |
| Always-on rules in `~/.gemini/config/rules/` | `~/.trae-cn/user_rules/*.md` for all projects, `.trae/rules/` for one project. Never add role lines to either. |
| Transcripts in `~/.gemini/antigravity/brain/<conversation-id>/...` | `~/Library/Application Support/Trae CN/logs/`. Confirm the current session's files before you read them. If you cannot find them, say so and skip the transcript step. |

Skill frontmatter needs `name` and `description`.
