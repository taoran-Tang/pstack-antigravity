# pstack in zcode

pstack skills use Antigravity names. In zcode, read this file once per session, then map each Antigravity name in a skill with the tables below. `<pstack>` is the folder that holds `skills/` and `docs/`. If an Antigravity field has no row, drop it and say so. Never pass a field or value the tool schema rejects.

## Tools

| Antigravity | zcode |
| --- | --- |
| `invoke_subagent` | `Agent` (alias `Task`), with `description`, `prompt`, and `subagent_type`. |
| `swarm`, `run_workflow` | One `Agent` call per worker in a single turn. |
| `ask_question` | `AskUserQuestion`. |
| `update_steps`, `update_focus` | `TodoWrite`. |
| Run another pstack skill ("the **name** skill") | `Read` `<pstack>/skills/<name>/SKILL.md` and follow it. When you tell the user to type it, write `/name`. |
| `run_command` with `rg` or `find` | `Bash` with `rg` or `find`. |
| `schedule` tool, `/schedule` | No built-in. Run the loop with `Bash`. |
| `send_message` to a running subagent | Start a fresh `Agent` and paste the earlier result into its brief. |
| `Skipped in Antigravity: <step>. <reason>.` | Write `Skipped in zcode: <step>. <reason>.` instead. |

## Subagent fields

| Antigravity | zcode |
| --- | --- |
| `TypeName: "poteto-agent"` | `subagent_type: "poteto-agent"`, once the agent file from the Agents section is installed. Until then omit `subagent_type`. |
| `TypeName: "self"` | Omit `subagent_type`, which selects zcode's `general-purpose` agent. |
| `TypeName: "research"` | Omit `subagent_type`, write "do not edit files" in the brief, and check `git status` afterward. |
| `TypeName: "comment-sicko"` | `subagent_type: "comment-sicko"`, once the agent file is installed. |
| `Workspace: "share"`, `Workspace: "branch"` | No worktree isolation on `Agent` that pstack can rely on. Tell the worker to run `git worktree add` first and work there. |
| `Workspace: "inherit"` | Omit. |
| `Model: inherit` | Omit `model`. |
| `Model: pro`, `flash`, `flash_lite` | Pass `model` only if the `Agent` schema lists it: the strongest for `pro`, the mid tier for `flash`, the lightest for `flash_lite`. Otherwise omit `model` and say so. |
| Background execution | Set `run_in_background: true`. Never poll. |

## Agents

zcode agents are Markdown files in `~/.zcode/agents/`. Copy `agents/poteto-agent.md` and `agents/comment-sicko.md` there and change the frontmatter:

- Drop `subagent: true` and `mainAgent: false`.
- Rewrite `tools` with zcode names. `poteto-agent`: `[Read, Edit, Write, Bash, TodoWrite, WebSearch]`. `comment-sicko`: `[Read, Edit, Bash]`.
- Keep `name` and `description`. The body stays as written.

## Models and setup-pstack

| Antigravity | zcode |
| --- | --- |
| `~/.gemini/config/rules/pstack-models.md` | `~/.zcode/pstack-models.md`. zcode does not load it on its own, so read the file when a step needs a role line. A missing file or line means `inherit`. |
| `invoke_subagent` `Model` values | Only the `model` values the live `Agent` schema lists. |

Follow the `setup-pstack` steps with these changes. Detect the tiers from the `Agent` schema. Write the rule to `~/.zcode/pstack-models.md`. Never add role lines to `~/.zcode/AGENTS.md`.

## Paths

| Antigravity | zcode |
| --- | --- |
| `~/.gemini/config/plugins/`, root `plugin.json` | `<repo>/.zcode/skills/`, `<repo>/.agents/skills/`, `~/.zcode/skills/`, or `~/.agents/skills/`. A plugin needs a marketplace, so prefer the skills folders for a local clone. |
| `.agents/skills/`, `~/.gemini/config/skills/` | `.agents/skills/`, `~/.zcode/skills/` |
| Transcripts in `~/.gemini/antigravity/brain/<conversation-id>/...` | `~/.zcode/cli/rollout/` holds session records. Confirm the current session's file before you read it. If you cannot find it, say so and skip the transcript step. |
| Antigravity `browser` subagent | No equivalent. Skip with the line and run the project's `verify-*` skill through `Bash`. |

Skill frontmatter needs `name` and `description`. A `description` over 1024 characters gets the skill dropped, and it is cut to about 250 characters when presented, so keep the trigger words at the front.
