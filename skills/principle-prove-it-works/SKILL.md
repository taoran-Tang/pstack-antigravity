---
name: principle-prove-it-works
description: "干完活宣布完成前，必须拿真实运行结果、实际值或 diff 来证明真的管用，不能只凭“编译过了”。"
---

# Prove It Works

Verify every output by checking the real thing directly: run the feature, read the actual value, inspect the diff. Proxies (file mtimes, self-reports, cached output, "it compiles") do not count. When a check fails, suspect the observation method before the system.

Script the check when you can. A deterministic script that reruns the comparison beats a one-time look. Keep its output where the human can see it, and commit it only when the trail must be auditable later.
