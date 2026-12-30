---
name: principle-migrate-callers-then-delete-legacy-apis
description: "推出新的内部接口时，顺手把老调用方一次性全迁过去并删掉旧接口，别留兼容性包袱。"
---

# Migrate Callers Then Delete Legacy APIs

- Update tests to assert the new contract, and delete tests that only protect pre-refactor implementation details

**When this applies:**
- No external users depend on backward compatibility
- The project can absorb coordinated breaking changes
- The new API is part of a simplification or refactor initiative
