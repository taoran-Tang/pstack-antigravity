---
name: principle-laziness-protocol
description: "重构、控 diff 或想加抽象层时，能删就删，优先用最小改动解决问题，别过度设计。"
---

# Laziness Protocol

- **Consolidate decisions.** Do not repeat the same choice in several places. Put it behind one source of truth and pass the result as a simple flag.
- **Minimize the diff.** Make the smallest change that solves the problem. Fewer lines beat "elegant" boilerplate.
