---
description: Trim state.md to the ≤150-line dashboard — move superseded narrative to state-archive.md, dedupe awaiting sections, then memory-commit
argument-hint: [optional: short reason]
---

The user wants `01-context/state.md` brought back to a lean dashboard. Do not delete history — archive it.

## Step 1 — Measure

```bash
wc -l 01-context/state.md
```

Note the before line count. If already ≤150 and structurally clean (one Awaiting table, no status banners, Where Things Stand is current-only), say so and stop unless the user still wants a rewrite.

## Step 2 — Trim against dashboard criteria

Keep in `state.md` only:
- **Where Things Stand** — current truth table/bullets (rewrite in place; no history)
- **Active Focus / Workstreams** — pointer table for multi-stream; one focus slug
- **In-Progress Work** — one focus, surface, next step, last files
- **Awaiting Human Decision** — **one** table of **blocking** items only (merge stacked dated sections)
- **Most Recent Commit**
- **External Systems State** — tables only; strip narrative banners
- **Open Risks** — short list
- **Resume Notes** — ≤3 bullets
- **Last updated** line

Move finished, superseded, or banner/changelog narrative into `01-context/state-archive.md` under:

```
## Archived: YYYY-MM-DD — <reason from $ARGUMENTS or "checkpoint trim">

[verbatim blocks]
```

Newest archive sections at the top. Create `state-archive.md` from the template shape if missing.

**Never append a status banner** when rewriting — current rows only.

## Step 3 — Optional activity rotation

If `activity-log.md` has more than ~30 session entries, move older entries to `01-context/activity-archive/YYYY-Qn.md` (create the folder as needed). Do not load archives at session start going forward.

## Step 4 — Memory commit + push

Stage only the memory files you changed (`state.md`, `state-archive.md`, maybe activity archives). Scan for secrets. Then:

```bash
git add <memory-files>
git commit -m "trim-state: <short reason>"
git push
```

Do **not** include product/code changes in this commit. Ask before committing those.

## Step 5 — Report

- Before/after line counts for `state.md`
- What moved to archive
- Commit SHA (or nothing to commit)

Arguments: $ARGUMENTS
