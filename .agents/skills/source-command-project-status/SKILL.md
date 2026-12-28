---
name: "source-command-project-status"
description: "Summarize the current state of this client project"
---

# source-command-project-status

Use this skill when the user asks to run the migrated source command `project-status`.

## Command Template

Give the user a concise status read on this client project. You must:

1. Read `AGENTS.md` to ground yourself in the project.
2. Read `01-context/decisions-log.md` and report:
   - Number of closed decisions
   - Any open decisions and why they're open
   - Any outstanding items the client owes us
3. Read the last 5 entries of `01-context/activity-log.md` and report what's been worked on recently.
4. Read `01-context/insights.md` and surface any recent observations that seem relevant.
5. Scan `02-deliverables/` and list what's been produced.
6. Call out anything that looks stale or blocked.

Keep the summary tight — one screen. The user should be able to read it in 60 seconds and know exactly where things stand. If something needs a decision from them, say so explicitly.
