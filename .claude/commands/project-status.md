---
description: Summarize the current state of this internal product
---

Give the user a concise status read on this internal product. You must:

1. Read `AGENTS.md` and `01-context/state.md` to ground yourself in the project.
2. **Health checks (call out loudly):**
   - If `state.md` is over **150 lines**, say so and recommend `/trim-state` (or run it if asked).
   - If `state.md` last-updated is older than **7 days** and there has been git activity since, recommend `/project-setup` reconcile mode.
3. Read `01-context/decisions-log.md` and report closed vs open decisions and any outstanding external dependencies.
4. Read only the last 2–3 entries of `01-context/activity-log.md` (skip archives).
5. Skim `01-context/insights.md` only if state/activity suggests something relevant — otherwise skip.
6. Scan `02-deliverables/` (and `workstreams/` if present) and list what's active.
7. Call out anything that looks stale or blocked.

Keep the summary tight — one screen. If something needs a decision from them, say so explicitly.
