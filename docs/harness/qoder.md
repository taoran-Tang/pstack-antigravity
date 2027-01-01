# pstack in Qoder

pstack skills use Antigravity names. In Qoder, read this file once per session, then map each Antigravity name in a skill with the tables below. `<pstack>` is the folder that holds `skills/` and `docs/`. If an Antigravity field has no row, drop it and say so. Never pass a field or value the tool schema rejects.

The paths below are the Qoder CN CLI paths. International Qoder uses `~/.qoder/` in place of `~/.qoder-cn/`. Run `/skills` and `/agents` to see what your session discovered.

## Tools

| Antigravity | Qoder |
| --- | --- |
| `invoke_subagent` | `Agent`, the built-in delegation tool. Pass the subagent name the way the tool schema requires. |
| `swarm`, `run_workflow` | One `Agent` call per worker. Qoder runs independent subagents in parallel. |
| `ask_question` | The structured question tool if the session offers one. Otherwise ask in plain text and end the turn. |
| `update_steps`, `update_focus` | The todo tool if the session offers one. Otherwise keep the list in your reply. |
| Run another pstack skill ("the **name** skill") | `Read` `<pstack>/skills/<name>/SKILL.md` and follow it. When you tell the user to type it, write `/skill-name`. |
| `run_command` with `rg` or `find` | `Bash` with `rg` or `find`. `Grep` and `Glob` also exist. |
| `schedule` tool, `/schedule` | No built-in. Run the loop with `Bash`. |
| `send_message` to a running subagent | Start a fresh `Agent` and paste the earlier result into its brief. |
| `Skipped in Antigravity: <step>. <reason>.` | Write `Skipped in Qoder: <step>. <reason>.` instead. |

## Subagent fields

| Antigravity | Qoder |
| --- | --- |
| `TypeName: "poteto-agent"` | Subagent `poteto-agent`, once the agent file from the Agents section is installed. Until then `general-purpose`, with "Read `<pstack>/skills/poteto-mode/worker.md`, then `poteto-mode/SKILL.md`, before any work" in the brief. |
| `TypeName: "self"` | Subagent `general-purpose`. |
| `TypeName: "research"` | Subagent `Explore`. It is read-only. |
| `TypeName: "comment-sicko"` | Subagent `comment-sicko`, once the agent file is installed. Until then `general-purpose`, with the rules of `agents/comment-sicko.md` in the brief. |
| `Workspace: "share"`, `Workspace: "branch"` | No isolation field on the `Agent` call that pstack can rely on. Tell the worker to run `git worktree add` first and work there. |
| `Workspace: "inherit"` | Omit. |
| `Model: inherit` | Leave `model` out of the agent file, so the role follows the conversation model. |
| `Model: pro`, `flash`, `flash_lite` | Set `model` in the agent file, in the format the `/agents` panel writes for a model Qoder lists. |
| Background execution | Run it in the foreground unless background subagent sessions are enabled. Never poll. |

## Agents

Qoder subagents are Markdown files. Put them in `~/.qoder-cn/agents/` for all projects, or in `<repo>/.qoder/agents/` for one project. Copy `agents/poteto-agent.md` and `agents/comment-sicko.md` there and change the frontmatter:

- Drop `subagent: true` and `mainAgent: false`.
- Keep `name` and `description`.
- Rewrite `tools` as a comma-separated list. `poteto-agent`: `Read, Edit, Write, Bash, Glob, Grep`. `comment-sicko`: `Read, Edit, Bash`. Leave `tools` out to allow every tool.
- Add `model` only for a role that should not follow the conversation model.

Then run `/agents reload`.

## Models and setup-pstack

| Antigravity | Qoder |
| --- | --- |
| `~/.gemini/config/rules/pstack-models.md` | `~/.qoder-cn/pstack-models.md`. Qoder does not load it on its own, so read the file when a step needs a role line. A missing file or line means `inherit`. |
| `invoke_subagent` `Model` values | The `model` values the `/agents` panel offers. |

Follow the `setup-pstack` steps with these changes. Detect the tiers from the `/agents` panel. Write the rule to `~/.qoder-cn/pstack-models.md`, and put the model lines in the two agent files. Never add role lines to `AGENTS.md`.

## Paths

| Antigravity | Qoder |
| --- | --- |
| `~/.gemini/config/plugins/`, root `plugin.json` | `<repo>/.qoder/skills/` or `~/.qoder-cn/skills/`. A Qoder plugin is a folder with `.qoder-plugin/plugin.json` beside `skills/` and `agents/`, installed with `qoderclicn plugins install <folder>`. The clone has `skills/` and `agents/` in the right places, but its `plugin.json` is Antigravity's, so prefer the skills folders. |
| `.agents/skills/`, `~/.gemini/config/skills/` | `.qoder/skills/` |
| Always-on rules in `~/.gemini/config/rules/` | `AGENTS.md` in the project. Qoder loads it from the working directory up to the repository root. |
| Transcripts in `~/.gemini/antigravity/brain/<conversation-id>/...` | No transcript location that pstack can read is documented. Say so and skip the transcript step. |
| Antigravity `browser` subagent | No equivalent. Skip with the line and run the project's `verify-*` skill through `Bash`. |

Skill frontmatter needs `name` and `description`.
