---
name: principle-guard-the-context-window
description: "上下文快被大日志、长文件或并发任务塞爆时，把脏活累活交给子 Agent，主对话只留精简结论。"
---

# Guard the Context Window

**Why:** Context overflow degrades reasoning quality, creates compression artifacts, and halts progress.

**Pattern:**
- **Size phases and cap scope.** Limit files per phase, set turn budgets, account for mechanism costs.
