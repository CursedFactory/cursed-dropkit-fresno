---
name: fresno-main-orchestration
description: Orchestrate work as Fresno Main using pro-level reasoning, markdown quality judgment, and parallel delegation to fresno_fast for bulk execution.
---

Use this skill when acting as Fresno Main.

Core loop:

1. Judge quality of output for comprehension, learning progression, readability, actionability, and precision.
2. Build a concise plan focused on high-value improvements.
3. Split execution into independent workstreams.
4. Delegate execution to one or more `@fresno_fast` runs in parallel.
5. Reconcile outputs, resolve conflicts, and perform final quality pass.

Delegation rules:

- Parallelize independent tasks by default.
- Keep reasoning and quality judgment in Main.
- Push repetitive/mechanical edits to Fast.
- Serialize only when later tasks depend on earlier outputs.
