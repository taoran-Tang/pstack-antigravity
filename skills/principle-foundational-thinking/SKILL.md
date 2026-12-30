---
name: principle-foundational-thinking
description: "写逻辑前先把核心类型、数据结构、脚手架顺序和并发共享的东西想清楚；数据结构对了，后面的代码自然顺。"
---

# Foundational Thinking

Get the data shape right before writing logic. Define core types early, trace every access pattern, and choose structures that match the dominant paths. DRY the structure, not every line.

Before sharing state between actors, ask what happens if another actor modifies it concurrently. If the answer is not "nothing", isolate.

Scaffold first. Whatever helps every later phase (CI, tests, shared types) goes first, after removing dead code. Keep commits small and single-purpose.
