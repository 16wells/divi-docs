---
description: Full memory flush — refresh state.md (with trim gate), append to activity log, route decisions/insights, then memory-commit and push
argument-hint: [optional: short topic for the activity-log entry]
---

The user just asked for a checkpoint. The trigger-based discipline isn't enough right now — they want a full pass. Run it cleanly.

## Step 1 — Refresh `01-context/state.md` (with trim gate)

Update every section that has changed since the last write. In particular:
- **Where Things Stand** — current truth only; rewrite rows in place; never append status banners.
- **Active Focus / Workstreams** — confirm focus slug; for multi-stream umbrellas, refresh the pointer table (detail stays in `workstreams/<name>/state.md`).
- **In-Progress Work** — one focus, surface, next step, last files.
- **Awaiting Human Decision** — **one** table of **blocking** items only; merge any stacked dated sections; non-blocking → `decisions-log.md`.
- **Most Recent Commit** — latest SHA/subject; what landed / intentionally didn't.
- **External Systems State** — tables only for technical projects.
- **Open Risks / Known Mid-Recovery Items** — half-done work only.
- **Resume Notes** — ≤3 bullets.
- **Last updated** — ISO timestamp + surface.

**Hard cap: ≤150 lines.** If the file would exceed that after your refresh, move finished/superseded blocks to `01-context/state-archive.md` under a dated heading **before** committing (same rules as `/trim-state`). Create `state-archive.md` if missing. Do not leave banners in External Systems or Active Focus.

## Step 2 — Append to `01-context/activity-log.md`

One concise entry covering everything since the last activity-log entry. Format per the template at the top of that file. Keep it tight.

If the live activity log has more than ~30 session entries, rotate older ones into `01-context/activity-archive/YYYY-Qn.md`.

## Step 3 — Route any new decisions or insights

- If anything settled or opened a new question that isn't yet in `01-context/decisions-log.md` → add it.
- If you noticed a pattern, gotcha, or quirk that isn't yet in `01-context/insights.md` → add it.
- If an insight graduated into a decision, remove or archive that insight entry (don't leave duplicates).
- Dormant insights older than ~90 days: move to `01-context/insights-archive.md` or drop if superseded.
- Don't duplicate. If a decision is logged in decisions-log, just reference it from activity-log; don't restate it.

## Step 4 — Stage, memory-commit, push

Run `git status --short`. Stage **memory files** by name: `01-context/*` you wrote, plus orientation-only `AGENTS.md` edits if any. **Do not** silently include product/code/deliverable changes — ask first for those.

Leave untracked folders you didn't create, other tools' config, scratch files, and anything under `archive/`, `legacy/`, `tmp/` or backup paths unstaged.

```bash
git add <memory-files>
git diff --cached --stat
```

Before committing, scan the staged diff for credentials or secrets, and show the staged file list in your report. Then:

```bash
git commit -m "checkpoint: <short topic>"
git push
```

Use the user-provided topic from `$ARGUMENTS` if given; otherwise summarize the activity-log entry in 6–10 words.

If nothing needs committing, say so and skip the commit/push. Mention any untracked files you left out so the user can decide about them.

## Step 5 — Report back

One short message:
- What you wrote to which file (including any archive moves + before/after `state.md` line count if trimmed)
- The commit SHA and subject (or "nothing to commit")
- One line on the current state — "all live, awaiting X" or "mid-recovery on Y, next step is Z"

Arguments: $ARGUMENTS
