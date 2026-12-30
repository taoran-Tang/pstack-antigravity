---
name: architect
description: "写代码前先把数据结构、函数签名和模块边界定清楚，并在实现过程中盯紧不跑偏。适用于 /architect、设计方案或不想一上来写歪的复杂任务。"
---

# Architect

Before writing code, trace every system the change touches, then sketch two different shapes for it (types, signatures, module boundaries) and pick the one where each piece of state has one owner, each task has one way to do it, and callers need to know least. Redesign instead of patching if workarounds repeat.

For a large or contested design, run the **arena** skill instead of sketching alone.
