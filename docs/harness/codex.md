# pstack in Codex

pstack skills use Antigravity names. In Codex, read this file once per session, then map each Antigravity name in a skill with the tables below. `<pstack>` is the folder that holds `skills/` and `docs/`. If an Antigravity field has no row, drop it and say so. Never pass a field or value the tool schema rejects.

## Before any delegation

Multi-agent is experimental and off by default. If your tool list has no `spawn_agent`, every delegation step runs in the main thread. Tell the user in one line how to turn it on, then continue without subagents:

```toml
# ~/.codex/config.toml
[features]
multi_agent = true
```

## Tools

| Antigravity | Codex |
| --- | --- |
| `invoke_subagent` | `spawn_agent`. Then `wait`, `send_input`, `resume_agent`, or `close_agent`. |
| `swarm`, `run_workflow` | One `spawn_agent` per worker, then `wait`. |
| `ask_question` | The structured question tool if the session offers one. Otherwise ask in plain text and end the turn. A subagent cannot ask, because it runs with non-interactive approvals. The lead asks. |
| `update_steps`, `update_focus` | The plan tool if the session offers one. Otherwise keep the list in your reply. |
| Run another pstack skill ("the **name** skill") | `Read` `<pstack>/skills/<name>/SKILL.md` and follow it. When you tell the user to type it, write `$name`. |
| `run_command` with `rg` or `find` | `shell` with `rg` or `find`. |
| `schedule` tool, `/schedule` | No built-in. Run the loop with `shell`. |
| `send_message` | `send_input` to a live agent, or `resume_agent` for a closed one. |
| `Skipped in Antigravity: <step>. <reason>.` | Write `Skipped in Codex: <step>. <reason>.` instead. |

## Subagent fields

| Antigravity | Codex |
| --- | --- |
| `TypeName: "poteto-agent"` | `agent_type: "poteto-agent"` once the role is registered (see Agents). Until then `"worker"`. |
| `TypeName: "self"` | `agent_type: "worker"`. |
| `TypeName: "research"` | `agent_type: "explorer"`. |
| `TypeName: "comment-sicko"` | `agent_type: "poteto-comment-sicko"` once registered. Until then `"worker"` with the rules of `agents/comment-sicko.md` in the brief. |
| `Workspace: "share"`, `Workspace: "branch"` | No isolation field. Workers share your sandbox and working directory. Tell each writable worker to run `git worktree add` first. |
| `Workspace: "inherit"` | Omit. |
| `Model: inherit` | Leave `model` and `model_reasoning_effort` out of the role file, so the role inherits the session. |
| `Model: pro`, `flash`, `flash_lite` | Set `model` and `model_reasoning_effort` in the role file: the strongest model at `high` for `pro`, a fast model at `medium` for `flash`, the lightest at `low` for `flash_lite`. Use only model ids Codex lists for you. |
| Background | Omit. `spawn_agent` returns at once and `wait` collects. Never poll. |

## Agents

Codex roles are TOML, not Markdown. Register two roles in `~/.codex/config.toml`:

```toml
[agents.poteto-agent]
description = "poteto-mode delegate that writes code. Reads worker.md and poteto-mode before any work."
config_file = "agents/poteto-agent.toml"

[agents.poteto-comment-sicko]
description = "Comment reviewer. Deletes needless comments and marks refactor targets. Never writes application code."
config_file = "agents/comment-sicko.toml"
```

Then write `~/.codex/agents/poteto-agent.toml` and `~/.codex/agents/comment-sicko.toml`. Each holds `developer_instructions` with the body of the matching file in `agents/`, plus the model lines from the Subagent fields table.

## Models and setup-pstack

| Antigravity | Codex |
| --- | --- |
| `~/.gemini/config/rules/pstack-models.md` | The role TOML files. When a step reads a role line, read the role file instead. |
| `setup-pstack` | It writes the two role TOML files with the model lines for the chosen budget. There is no role-line file. |

## Paths

| Antigravity | Codex |
| --- | --- |
| `~/.gemini/config/plugins/`, root `plugin.json` | `<repo>/.agents/skills/` or `~/.agents/skills/`. A plugin uses `.codex-plugin/plugin.json` and a marketplace. |
| `.agents/skills/`, `~/.gemini/config/skills/` | `.agents/skills/` |
| Transcripts in `~/.gemini/antigravity/brain/<conversation-id>/...` | `~/.codex/sessions/`. Confirm the current session's file before you read it. If you cannot find it, say so and skip the transcript step. |
| Antigravity `browser` subagent | No equivalent. Skip with the line and run the project's `verify-*` skill through `shell`. |

Codex caps the initial skill list at 2% of the context window, so a 60-skill set can be trimmed. Invoke `$poteto-mode` explicitly. The `principle-*` skills are read by path, so they need no listing.
