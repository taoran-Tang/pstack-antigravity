# pstack in dsh

pstack skills use Antigravity names. In dsh, read this file once per session, then map each Antigravity name in a skill with the tables below. `<pstack>` is the folder that holds `skills/` and `docs/`. If an Antigravity field has no row, drop it and say so. Never pass a field or value the tool schema rejects.

## Tools

| Antigravity | dsh |
| --- | --- |
| `invoke_subagent` | `subagent`. The name is set in the active preset, so use the delegation tool your tool list shows. It returns the child's name at once. A completion notice arrives when the child settles. |
| `swarm`, `run_workflow` | One `subagent` call per worker. Use `workflow` only when the user asks for a large multi-agent run. |
| `ask_question` | `ask_user_question`. Put the recommended option first and add `(Recommended)` to its label. A running child cannot ask, so the lead asks. |
| `update_steps`, `update_focus` | `todo_write`. |
| Run another pstack skill ("the **name** skill") | The `skill` tool loads it by name, or read `<pstack>/skills/<name>/SKILL.md`. When you tell the user to type it, write `/name`. |
| `run_command` | `bash`. |
| `schedule` tool, `/schedule` | No built-in. Run the loop with `bash`. |
| `send_message` | Send a message to the named child. Local children keep their session. |
| `Skipped in Antigravity: <step>. <reason>.` | Write `Skipped in dsh: <step>. <reason>.` instead. |

## Subagent fields

| Antigravity | dsh |
| --- | --- |
| `TypeName: "poteto-agent"` | No agent type files. Put the role in the brief: "Read `<pstack>/skills/poteto-mode/worker.md`, then `poteto-mode/SKILL.md`, before any work." |
| `TypeName: "self"` | No field. State the task and the write scope in the brief. |
| `TypeName: "research"` | No field. Write "read-only, do not edit files" in the brief. Check `git status` afterward. |
| `TypeName: "comment-sicko"` | Paste the rules of `agents/comment-sicko.md` into the brief. |
| `Workspace: "share"`, `Workspace: "branch"` | A child inherits the parent's working directory and permissions. Tell a writable worker to run `git worktree add` first. |
| `Model: inherit`, `pro`, `flash`, `flash_lite` | Pass `model` only if the `subagent` schema has one. Otherwise omit it. Every role then runs on the session model. |
| Background | Omit. The tool returns at once and notifies on completion. Never poll. |

## Models and setup-pstack

dsh has no role-line file that pstack can write. `setup-pstack` only writes the chosen budget to `~/.dsh/pstack-models.md`, and every role runs on the session model. When a step reads a role line, treat it as `inherit`.

## Paths

| Antigravity | dsh |
| --- | --- |
| `~/.gemini/config/plugins/`, root `plugin.json` | `<project>/.dsh/skills/`, `<project>/.agents/skills/`, `~/.dsh/skills/`, or `~/.agents/skills/`. Plugins are configured in `~/.dsh/profiles/web/cordis.patch.yml` and are not needed for skills. |
| `.agents/skills/`, `~/.gemini/config/skills/` | `.dsh/skills/`, `.agents/skills/` |
| Transcripts in `~/.gemini/antigravity/brain/<conversation-id>/...` | `~/.dsh/sessions/`. Confirm the current session's folder before you read it. If you cannot find it, say so and skip the transcript step. |
| Antigravity `browser` subagent | No equivalent. Skip with the line and run the project's `verify-*` skill with `bash`. |

Only `<name>/SKILL.md` directly under a skill root is discovered. A `SKILL.md` nested deeper, such as `automations/benny/skills/*/SKILL.md`, is not.
