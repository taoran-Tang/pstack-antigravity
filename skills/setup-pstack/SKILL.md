---
name: setup-pstack
description: "配置 Antigravity 子 Agent 在不同岗位上用的模型档位（inherit / pro / flash / flash_lite）和预算，生成 ~/.gemini/config/rules/pstack-models.md。适用于 /setup-pstack。"
---

# Setup pstack (Antigravity)

Write `~/.gemini/config/rules/pstack-models.md`, a global Antigravity rule (no frontmatter, always on) that sets pstack's `invoke_subagent` `Model` tier per role.

Not in Antigravity → read `../../docs/harness/<harness>.md` relative to this file first, named after the harness you run in, and follow its "Models and setup-pstack" section wherever this skill names a tier value or a file path. When the file is missing, resolve the real path of this file first.

## Steps

### 1. Detect available model tiers

In Antigravity, `invoke_subagent` accepts these `Model` values:

- `inherit` (uses the active conversation's model — always recommended as the default unless the user asks for another tier)
- `pro` (larger model for complex reasoning, architecture, and hard bugs)
- `flash` (lighter, faster model for routine tasks and parallel coverage)
- `flash_lite` (lightest, fastest model for trivial or high-volume tasks)

Check the active `invoke_subagent` tool schema in this session and only write values that schema accepts.

### 2. Load current state

If `~/.gemini/config/rules/pstack-models.md` already exists, read it and treat its `# budget` line and role values as the current choices. Otherwise start from the defaults in step 5. Drop any retired role lines not listed in step 5.

### 3. Budget, map, and confirm

**(a) Ask for a budget.** Use `ask_question` with these exact options, noting the current budget if the rule file exists (otherwise note `balanced` matches the Antigravity defaults):

- `large — pro for deep roles, inherit for panels`
- `balanced — inherit by default (matches parent model)`
- `small — flash for routine/worker roles, inherit for judgment`

**(b) Apply it.** Map each role to an `invoke_subagent` `Model` value:

- `large`: `feature, refactoring`, `bug-fix`, `perf-issue`, `hillclimb`, `judgment and prose` → `pro`; `swarm workers` → `inherit`; panel lists (`arena runners`, `arena cross-judge pool`, `interrogate reviewers`) → `pro, inherit, flash` (or `pro, inherit` for the cross-judge pool).
- `balanced`: all single roles → `inherit`; `arena runners` / `interrogate reviewers` → `inherit, pro, flash`; `arena cross-judge pool` → `pro, inherit`.
- `small`: `feature, refactoring`, `bug-fix`, `perf-issue`, `hillclimb` → `inherit`; `judgment and prose` → `inherit`; `swarm workers` → `flash`; `arena runners` / `interrogate reviewers` → `inherit, flash, flash_lite`; `arena cross-judge pool` → `inherit, flash`.

Note: Antigravity runs subagents on the tier specified in `Model` (it does not expose vendor-specific Cursor slugs like `claude-opus-5-5-xhigh-fast` or `gemini-4-neon-xhigh`). In panel roles, the list length still sets the fan-out count, and cross-judges run as an independent subagent instance even when sharing a model family.

**(c) Show the roles and confirm.** Display every role with its planned `Model` value and confirm via `ask_question` whether to write as-is or adjust specific roles.

### 4. Validate

Every value written must be one of `inherit`, `pro`, `flash`, `flash_lite` (matching the live `invoke_subagent` schema). If any entry is invalid, stop and ask again.

### 5. Write the rule

Write `~/.gemini/config/rules/pstack-models.md` with plain markdown and no YAML frontmatter (standalone Antigravity global rules do not use frontmatter). Overwrite the whole file so re-runs stay idempotent:

```markdown
# pstack model configuration (Antigravity)

One line per role. Delete a line to fall back to the skill default (`inherit`).
Valid values match `invoke_subagent`'s `Model` parameter: `inherit`, `pro`, `flash`, `flash_lite`.
For panel roles (`arena runners`, `interrogate reviewers`), list length sets parallel fan-out count.

# harness: antigravity
# defaults: 1
# budget: balanced (inherit)
feature, refactoring: inherit
bug-fix: inherit
perf-issue: inherit
hillclimb: inherit
judgment and prose: inherit
arena runners: inherit, pro, flash
arena cross-judge pool: pro, inherit
swarm workers: inherit
interrogate reviewers: inherit, pro, flash
```

### 6. Confirm

Tell the user the rule was written to `~/.gemini/config/rules/pstack-models.md` and applies to future sessions. Re-running `setup-pstack` updates it.

### 7. Offer a verification skill (optional)

Check whether the project has a scripted way to drive the real app for proof (a `.agents/skills/verify-*/` skill or existing harness). If not, offer once to generate one with the `create-verification-skill` skill. On no, move on without pushing.

### 8. Offer a formal verification skill (optional)

Check whether the project already has a formal verification skill. If not, offer once to generate one with the `create-formal-verification-skill` skill. On no, move on without pushing.
