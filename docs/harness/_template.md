# pstack in <harness>

pstack skills use Antigravity names. In <harness>, read this file once per session, then map each Antigravity name in a skill with the tables below. `<pstack>` is the folder that holds `skills/` and `docs/`. If an Antigravity field has no row, drop it and say so. Never pass a field or value the tool schema rejects.

<!--
How to use this template:
1. Copy this file to docs/harness/<name>.md. <name> is the harness's name in lower case, and it must be a name the agent can guess for itself.
2. Fill every row from the harness's own documentation. Keep the left column unchanged, because it lists every Antigravity name that appears in the skills.
3. Drop a section the harness does not need. When the harness lacks a mechanism, say in the matching row how the agent works around it.
4. Delete this comment. No other file needs a change. poteto-mode and worker.md tell every agent to read the table named after its harness.
-->

## Tools

| Antigravity | <harness> |
| --- | --- |
| `invoke_subagent` | |
| `swarm`, `run_workflow` | |
| `ask_question` | |
| `update_steps`, `update_focus` | |
| Run another pstack skill ("the **name** skill") | |
| `run_command` with `rg` or `find` | |
| `schedule` tool, `/schedule` | |
| `send_message` to a running subagent | |
| `Skipped in Antigravity: <step>. <reason>.` | Write `Skipped in <harness>: <step>. <reason>.` instead. |

## Subagent fields

| Antigravity | <harness> |
| --- | --- |
| `TypeName: "poteto-agent"` | |
| `TypeName: "self"` | |
| `TypeName: "research"` | |
| `TypeName: "comment-sicko"` | |
| `Workspace: "share"`, `Workspace: "branch"` | |
| `Workspace: "inherit"` | |
| `Model: inherit` | |
| `Model: pro`, `flash`, `flash_lite` | |
| Background execution | |

## Agents

State where the harness keeps agent definitions, in what format, and how the two files in `agents/` map onto it. When the harness has no agent definitions, say to put the role in the brief instead.

## Models and setup-pstack

| Antigravity | <harness> |
| --- | --- |
| `~/.gemini/config/rules/pstack-models.md` | |
| `invoke_subagent` `Model` values | |
| `setup-pstack` | |

## Paths

| Antigravity | <harness> |
| --- | --- |
| `~/.gemini/config/plugins/`, root `plugin.json` | |
| `.agents/skills/`, `~/.gemini/config/skills/` | |
| Transcripts in `~/.gemini/antigravity/brain/<conversation-id>/...` | |
| Antigravity `browser` subagent | |
