# Activity Log — Divi 5 Technical Documentation

> **Cross-surface handoff file.** This is how a Claude agent in Cowork knows what a Claude agent in Chat (or Claude Code) already worked on, and vice versa. Every session appends one entry. Read the most recent 5–10 entries at the start of a work session before doing anything.

## How to Use This File

**At the start of a session** — scan the last few entries to see:
- What was the previous agent working on?
- What's in progress but not finished?
- Were any decisions logged that I should know about?
- Is anything queued up for me specifically?

**At the end of a session** — append a new entry with:
- Date (ISO format: `2026-04-17`)
- Surface (Cowork, Claude Code, Claude.ai Chat, or Claude.ai Project)
- What you did (brief — one or two sentences per item)
- What's in progress / partial
- What's queued for next session

**Keep entries short.** This file is read at the top of every session. If it gets bloated, it stops getting read. Aim for 5–10 lines per entry max. Details belong in the decisions log or the actual deliverable file.

**Do not duplicate the decisions log.** If a decision was made, log it in `decisions-log.md` and reference it here — don't restate it.

---

## Session Entries (newest first)

### 2026-12-19 - Claude Code on the Web - Anchor links recipe (draft PR #5)

- Added `docs/recipes/anchor-links-id-bookmarks.md` with Part 1 (set the ID, Documented), Part 2 (link to `#id`, Needs Testing), a 16wells.dev test checklist, troubleshooting and related links. Added the nav entry in `mkdocs.yml` and a line in `docs/recipes/index.md`.
- Skip's first paste was truncated; he re-sent the full spec. PR #5 stays a draft.
- Queued: Skip verifies Part 2 on 16wells.dev, then the page is relabeled Documented.

### 2026-10-01 — Claude Code on the Web — Fixed the 11 unrelated table mismatches

- Skip said "continue on the mismatches," picking up the 11 escaped-pipe-suspected instances flagged (but not investigated) at the end of the previous session.
- Checked each of the 7 affected files individually rather than batch-fixing. 6 turned out to be genuine content containing a literal `|` that was never escaped for markdown tables: a CSS border-radius format example, Divi's `#dt-tabs|1` tab-anchor URL syntax, Mailchimp's `*|MERGE|*` merge-tag syntax, and an SEO "separator character" example repeated identically in 4 rows across 2 files (Extra/Divi theme options share the same copy). Fixed by escaping each as `\|`.
- The 7th (`how-to-change-server-s-maximum-upload-file-size.md`) was a different, genuine scrape-garbling artifact — a stray empty cell splitting one value across two columns. Fixed the structural break only (merged the empty cell away); did not rewrite the file's other rows, which have the same pre-existing truncated-prose quality issue but are out of scope here.
- Caught a bug in my own verification script before trusting its "zero remaining" result: it counted raw `|` characters and didn't know about `\|` escaping, so it still flagged the rows I'd just correctly fixed. Fixed the detector to split on unescaped pipes only, then re-verified clean.
- Also caught and fixed a self-inflicted mistake while logging this in `insights.md`: an earlier edit had overwritten the 2026-08-10 round-trip-bug entry's heading with a duplicate title, leaving its body mislabeled. Restored the correct heading.
- `mkdocs build` clean, spot-checked rendered HTML for all 4 non-trivial cases. Committed and pushed directly to `main`.
- **In progress:** none — `docs/modules/` now has zero table column-count mismatches.
- **Queued:** Rewrite `how-to-change-server-s-maximum-upload-file-size.md`'s other rows (systemic truncated prose, not a structural issue); the broader `state.md` refresh for ~8 weeks of unlogged bot commits; the ~50-page manual enrichment; screenshots.

### 2026-10-01 — Claude Code on the Web — Fixed the 36-file malformed-table defect

- Skip said "go ahead and fix the 36 files, option A" (delete the redundant AUTO-ADDED rows), following up on the live-site check logged earlier today.
- Before mass-applying: individually checked the 4 files that showed an unusual mismatch direction in the earlier scan. Found `the-svg-module-in-divi-5.md` and `the-timeline-module-in-divi-5.md` are NOT the common case — their AUTO-ADDED rows are the only real settings content on those stub pages, with no Options Group table being duplicated. Deleting them under a literal reading of "option A" would have gutted the only documentation those two modules have.
- Built the fix as a per-row rule instead of a per-file one: redundant (setting name already documented earlier in the same table, or a bare tab-name restatement) → delete; genuinely new → keep, reformatted to the table's actual column count. Also deleted a universal `Save`/`Exit` boilerplate-fragment pattern (`k on the{X}button.`) found near-identically in almost every file.
- Result: 420 redundant rows deleted across 34 files, 125 rows reformatted (padded/collapsed) and kept across all 36 — including full preservation of the 30 real SVG settings and 40 real Timeline settings.
- Verified with an independent script pass: zero remaining column-count mismatches in the 36 files (one pre-existing escaped-pipe false positive confirmed harmless). `mkdocs build` clean. Spot-checked rendered HTML for `modules/code/` (no dupes) and `modules/the-svg-module-in-divi-5/` (all settings intact, columns aligned).
- Committed, pushed directly to `main` (no PR — per the 2026-08-29 policy change), "Deploy Divi Docs" GH Actions workflow confirmed green.
- Logged the per-row-not-per-file reasoning in `insights.md`, closed the decision in `decisions-log.md`.
- **In progress:** none.
- **Queued:** Investigate 11 mismatched-table instances found in *unrelated* files during this fix's verification sweep (no AUTO-ADDED marker, different root cause — not yet confirmed real vs. false positive). See `state.md` Open Risks.

### 2026-10-01 — Claude Code on the Web — Live-site spot-check, found a pre-existing defect

- Skip asked for a live-site check to confirm the 2026-08-10 backlog-clear rendered correctly. Checked the homepage, the new `the-post-filter-module-in-divi-5` stub page, and the modules index — all clean.
- `docs/modules/code.md` on production showed a malformed Design/Advanced tab table. Traced it: `auto_update_page()` appends AUTO-ADDED settings rows after "the last table row it finds" in a tab section without checking the table is the right shape — when a tab's only table is a 2-column `Options Group | Description` summary (no per-setting table), the 3-column AUTO-ADDED rows land in it anyway, producing a column-count mismatch that renders with blank/misaligned descriptions.
- This is a different bug from the 2026-08-10 round-trip fix, and predates that session (traced to the original `286ec90`, 2026-05-06). The 2026-08-10 bulk-apply didn't touch `code.md` and its duplicate-row spot-check wouldn't have caught this class of defect (structural mismatch, not literal text duplication).
- Confirmed the same pattern in **36 of the ~37 files** that have ever had AUTO-ADDED rows, via a script comparing cell-count of each table row to the row before it.
- Logged full root cause + file-count methodology in `insights.md`, opened a decision in `state.md` on fix approach (delete the redundant rows vs. give them a proper table), did not touch any `docs/` content pending Skip's call.
- **In progress:** none — this was a check + report, not a fix.
- **Queued:** Fix the 36-file table defect once Skip picks an approach; also do a fresh `state.md`/`activity-log.md`/`decisions-log.md` audit of the ~8 weeks of unlogged bot commits since 2026-08-10 (same pattern as the earlier refresh).

### 2026-08-10 — Claude Code on the Web — Backlog clear + merge to main

- Skip authorized: "Apply all changes and push to production, then merge everything to main," acting on the open decision from the earlier `state.md` refresh this same day.
- Confirmed this session's egress can reach `elegantthemes.com`/`help.elegantthemes.com` directly (the 2026-05-22 block no longer applies here).
- Before bulk-applying, found a real bug in `scripts/monitor_updates.py`: `auto_update_page()` wrote AUTO-ADDED rows without a closing pipe, making them invisible to its own re-parser — a second run on an already-updated file would have silently duplicated every previously-added row. Caught it via a dry run that showed exact duplicates in 13 files, reverted, fixed the row template + parser (see `insights.md`), and normalized 434 pre-existing old-format rows across 20 files so the fix protects them too.
- Re-ran the bulk apply cleanly: **+470 settings rows across 22 module pages**, 0 errors, spot-checked for duplicates (found none — only pre-existing unrelated boilerplate repeats). ~50 builder/options-groups/troubleshooting pages in the report were left untouched — the tool can't insert into their non-tab table format (known limitation, same as 2026-05-06).
- Created 2 new stub pages via `create_stub_page()`: `the-post-filter-module-in-divi-5.md`, `the-post-filter-items-in-divi-5.md`. Added both to `mkdocs.yml` nav and `docs/modules/index.md` status table; also backfilled 4 pre-existing stub pages (Timeline, SVG, Table of Contents, Instagram Feed) that were missing from that same status table since 2026-05-22.
- Fixed the confirmed 404 in `the-breadcrumbs-module-in-divi-5.md:34` (ET article ID changed: `12022773` → `13644980`, verified live). Verified the `16wells.com` 403 is a checker false positive (curl confirms 301→200) and added it to `scripts/external_link_allowlist.txt`.
- `mkdocs build` clean — no errors, no broken cross-reference links, only pre-existing screenshot-placeholder warnings.
- Committed and pushed to `claude/divi-docs-last-update-9ox7ij`, then merged PR #2 to `main` (production). Site deploy runs via the existing GitHub Actions gh-pages workflow on push to `main`.
- **In progress:** none.
- **Queued:** See `state.md` Resume Notes — manual enrichment of the ~50 non-tab-format pages, proofreading the 2 new stub pages' garbled auto-extracted text, and screenshot capture.

### 2026-08-10 — Claude Code on the Web — `state.md` refresh + backlog audit

- User asked when the docs were last updated, then asked for a `state.md` refresh. Found the file was stale since 2026-06-05 while `divi-docs-bot` had been running weekly monitor + monthly audit cron jobs unattended for 2 months (12 automated commits, `6290d7ef`→`3dcd98b5`), none of which were logged here since they're automated, not session work.
- Audited `reports/update-report-2026-08-10.md` and `reports/external-link-check-2026-08-10.md`: found a real ~70-page settings-diff backlog never applied, 2 new ET articles with no stub pages yet (Post Filter Module, Post Filter Items), 1 confirmed 404 and 1 confirmed 403 (rest of the 127 "failed" links are `429` rate-limit noise from the checker, not real breakage).
- Rewrote `01-context/state.md` In-Progress Work, Awaiting Human Decision, Most Recent Commit, Scheduled/Recurring Jobs, Open Risks, and Resume Notes sections to reflect this.
- **In progress:** none — this was a memory-file refresh only, no doc content changed.
- **Queued:** See `state.md` Resume Notes — bulk-apply the settings-diff backlog, create the 2 new module stubs, fix the confirmed broken links.

### 2026-06-05 — Cursor — Divi 5.7 gradient editor + text effects doc pass

- Reviewed ET theme release [New Gradient Editor, Gradient Variables, Text Effects and More](https://www.elegantthemes.com/blog/theme-releases/new-gradient-editor-gradient-variables-text-effects-and-more) (June 5, 2026 email).
- Updated `docs/builder/gradient-builder.md` (major): Gradient Picker panel, gradient field type, gradient variables, text gradient fills, attribute workflows, Divi 5.7 version note, ET tutorial link.
- Updated variable docs: `global-variables.md`, `design-variables.md` — seventh type **Gradient**.
- Updated typography/background option groups: `text.md`, `heading-text.md`, `title-text.md`, `background.md` — gradient/image fills and text stroke (Divi 5.7+).
- Cross-linked workflow docs: `copy-paste-attributes.md`, `find-replace-attributes.md`, `style-inspector.md`; `heading.md`, `text.md` module refs; `builder/index.md`.
- Added row to `planning/et-blog-tutorials-map.md`. `mkdocs build` succeeds (screenshot-placeholder warnings only).
- **Queued:** Capture Gradient Picker + text-effect screenshots on live Divi 5.7.

### 2026-05-22 — Claude Code on the Web — Five New Modules announcement stubs

- Digested the ET *Five New Modules for Divi 5* announcement (Timeline, Breadcrumbs, Table of Contents, SVG, Instagram Feed). Created stub pages for the four missing modules (`docs/modules/the-timeline-module-in-divi-5.md`, `the-svg-module-in-divi-5.md`, `the-table-of-contents-module-in-divi-5.md`, `the-instagram-feed-module-in-divi-5.md`) plus the related builder page (`docs/builder/aspect-ratio-image-framing-and-image-presets-in-divi-5.md`). Added `## Elegant Themes tutorials` sections linking the blog post on each new page and on the existing Breadcrumbs page. Added the blog row to `planning/et-blog-tutorials-map.md`. Updated `mkdocs.yml` nav and ran `mkdocs build` cleanly. Stubs have TODO settings tables because the sandbox network policy blocks `elegantthemes.com` / `help.elegantthemes.com` (see insights). Next weekly monitor run with network access should fill them in.
- See decision: stubs-vs-full-pages (2026-05-22).

### 2026-05-21 — Claude Code — Re-template from `client-project` to `internal-product`

- Renamed `01-context/client-profile.md` → `01-context/product-charter.md` via `git mv` and substantially expanded the content into the internal-product charter schema (One-liner, Stage, Why We're Building It, The User with three audiences, Anti-persona, Content Layers table, Scope Boundaries, Success/Kill Criteria, Editorial Voice, Trust Signals). Original positioning preserved and built out.
- Updated `CLAUDE.md` with surgical additions only (CLAUDE.md was previously highly customized for the MkDocs task-doc shape and is intentionally not template-shaped):
  - Added "Who You're Working For" section establishing internal-product framing (16Wells-owned, public users = Divi 5 implementers + AI assistants).
  - Updated "How to Get Oriented" table to reference `product-charter.md`.
  - Added Karpathy "Working Style" section with one Divi-doc-specific tweak (verification step calls out `mkdocs build`).
  - Added Git Operations + File Editing sections (these were previously absent from this CLAUDE.md).
- Preserved the entire Content Types table, Common Tasks, Rules, and Task Files sections — they are project-specific operational content and out of scope for the re-templating.
- README.md is already well-shaped and doesn't reference `client-profile.md`, so no README changes needed.

### 2026-05-06 — Cowork — Filterable Gallery plugin + recipe page + standalone GitHub repo
- Built the Divi 5 Filterable Gallery WordPress plugin from chunk 1 → v1.2.5 across three feature chunks plus several rounds of bug fixes (final zip: `divi5-filterable-gallery-v1.2.5.zip` in `02-deliverables/`).
- Five notable bugs caught and fixed during the build: (1) Python escape collision in patch tooling produced broken PHP echo statement in v1.1.0 (fixed via single-quoted PHP strings for static HTML); (2) "Unsaved changes" indicator on page load — root cause was CSS specificity, not JS event timing chased through three versions (display:inline-flex on indicator span overrode the [hidden] attribute's user-agent default); (3) gallery items leaving layout gaps when filtered out — switched from opacity+height:0 to display:none !important; (4) live preview pane needed to be in same column as CSS editor with maximize-toggle (v1.2.4 layout restructure to grid-template-areas); (5) class reference sidebar overflowing preview in maximized mode — fixed in v1.2.5 by JS-pinning reference's max-height to editor's measured height + ResizeObserver to keep them in sync.
- Wrote `docs/recipes/divi5-filterable-gallery.md` documenting the v1.2.5 feature set; integrated 5 screenshots Skip captured (overview, categories-admin, tag-image, filter-row, settings-editor); updated `mkdocs.yml` Recipes nav and `docs/recipes/index.md`. `mkdocs build` succeeds cleanly with zero recipe-related warnings.
- Built standalone GitHub repo at `02-deliverables/divi-filterable-gallery/` ready to push to `git@github.com:16wells/divi-filterable-gallery.git`: README.md (GitHub-flavored, links back to docs site + 16wells.com), full GPL-2.0 LICENSE, .gitignore, CONTRIBUTING.md, plus complete plugin source. Initialized as git repo, committed, tagged v1.2.5. Added `02-deliverables/divi-filterable-gallery/` to divi-docs's `.gitignore` to prevent nested-repo conflicts.
- **In progress:** none.
- **Queued:** Skip needs to: (1) `cd 02-deliverables/divi-filterable-gallery/ && git remote add origin git@github.com:16wells/divi-filterable-gallery.git && git push -u origin main --tags` to push the plugin repo; (2) on GitHub, create a v1.2.5 Release with the zip attached; (3) commit the recipe page + nav update + index update + screenshots + activity log to the divi-docs repo via standard `git add docs/ mkdocs.yml 01-context/ .gitignore && git commit -m "Add Divi 5 Filterable Gallery recipe" && git push`.

### 2026-05-06 — Cowork — Settings-table update pass (May 4 monitor report)
- Ran `auto_update_page()` directly from bash for all 59 pages flagged in the May 4 monitor report, bypassing hash detection (hashes were already updated by the monitor run).
- Added **438 settings rows** across **20 module files**: tabs, woo-product-price, woo-product-tabs, text, code, woo-checkout-billing, icon, woo-breadcrumbs, login, woo-related-products, woo-product-images, testimonial, audio, blog, blurb, contact-form, woo-product-title, woo-product-reviews, heading, bar-counter.
- 39 builder/css-reference/options-groups/troubleshooting pages skipped ("no new settings") — most were fully rewritten from ET source earlier in the session and already had complete tables.
- Final `mkdocs build`: 0 broken cross-reference links. Screenshot-placeholder warnings only (expected).
- **In progress:** none
- **Queued:** User needs to commit: `git add docs/ && git commit -m "Add 438 settings rows to 20 module files via auto_update_page" && git push`. Screenshot capture still needed for all new pages (requires live Divi 5 site).

### 2026-05-06 — Cowork — Full backlog clear from May 4 monitor report
- Reformatted 9 raw-scraped ET pages to proper SKILL.md template (Contact Form 7 Styler, Canvas Portal, Breadcrumbs, Variable Generator, New Form Field Options, Fields/Checkbox/Radio Option Groups, Ken Burns Effect).
- Enriched 47 TODO stub pages across `docs/builder/`, `docs/modules/`, and `docs/troubleshooting/` — worked in 5 parallel batches. Every stub replaced with full settings tables, step-by-step instructions, screenshot placeholders, tips, and related links.
- Fixed all broken cross-reference links site-wide (two Python batch-replacement passes + manual edits); build ends with 0 errors, 0 broken-link warnings.
- mkdocs.yml nav was already complete from a Cursor session earlier that day — no nav changes needed.
- **In progress:** none
- **Queued:** 41 pages in the monitor report have settings-table additions to incorporate (lower priority — individual page updates). Screenshot capture still needed for all new pages (requires live Divi 5 site).

### 2026-05-06 — Cowork — Retrofit project-memory scaffold
- Added `01-context/` files: `activity-log.md`, `decisions-log.md`, `insights.md`, `client-profile.md`, and `project-scope.md`.
- Added `02-deliverables/kickoff-notes.md` plus folder readmes for `03-assets/`, `04-research/`, and `05-build/`.
- Added `.claude/commands/` files and `.claude/skills/project-setup/SKILL.md`.
- Added continuity sections to root `CLAUDE.md`: orientation table, `activity-log.md`/`insights.md` guidance, and cross-surface handoff instructions.
- Created empty subfolders with `.gitkeep`: `03-assets/copy/`, `03-assets/photos/`, `03-assets/brand/`, `04-research/competitors/`, `05-build/wireframes/`.
- Refined `01-context/client-profile.md` and `01-context/project-scope.md` to project-native language and removed generic scaffold TODOs.
- **In progress:** none
- **Queued:** Use these files as the baseline for future decision and session logging.

### 2026-05-06 — Cowork — Project setup
- Created retrofit context files from the template and filled placeholders for this documentation repo.
- Kept existing site/runtime files untouched while adding only project-memory scaffolding.
- **In progress:** _(nothing yet)_
- **Queued:** First working session

---

## Entry Template (copy this when adding a new entry)

```
### YYYY-MM-DD — [Surface] — [Short topic]
- [What you did — bullet per item, one sentence each]
- **In progress:** [Anything left partial — or "none"]
- **Queued:** [What the next session should pick up — or "none"]
```

---

## What Belongs Here vs. Elsewhere

| If it's... | Log it in... |
|---|---|
| A concrete decision (closed or open) | `decisions-log.md` |
| Something the client owes us | `decisions-log.md` → Outstanding From Client |
| Working state / what I did today | **This file** |
| A draft copy or asset | The actual file in `03-assets/` |
| Research findings | The appropriate file in `04-research/` |

If you're ever unsure, err toward logging it here briefly with a pointer to where the full artifact lives.


## 2026-11-04 — Claude Code — Divi update pass (Components, MCP status)
- Ran weekly monitor (dry-run): 0 new ET help-center articles; 24 settings flagged on `builder/divi-5-update-status.md` (not applied); content hashes refreshed.
- Found the monitor does not discover the Components help-center collection (articles 17438180/185/188/191/193). Wrote `docs/builder/components.md` (original wording, 5.15+) and added to nav + builder index.
- Divi 5.15 (Oct 2026) is the latest numbered release-notes post; ET posts weekly feature releases (Icon Manager, Multi-Select, Variable Math, Loop Filter, Variable Fonts, Divi AI Agents) rather than numbered notes.
- MCP: no official Elegant Themes Divi MCP exists as of this date (only an unconfirmed "coming" comment). Added `docs/playbooks/divi-mcp-servers.md` documenting the AI Agent plus third-party servers, flagged as unaffiliated.

## 2026-11-04 (2) — Claude Code — Divi update pass, part 2
- Skip's email "First Look at the Divi MCP!" (2026-11-04) confirms: Divi AI Agent released (~200 agentic tools), official Divi MCP "coming soon" (preview video, no date). Updated `playbooks/divi-mcp-servers.md` accordingly.
- Latest release is Divi 5.18.2 (2026-11-02), per the Help Center "Divi 5 Update Status" changelog (the `divi-5-update-status.md` source). Added `builder/divi-5-release-history.md` (5.0 to 5.18.2 timeline, features to version) and set `divi_version` on new/rewritten pages.
- Replaced the 4 garbled auto-stubs with real pages: Slot module, Variable Math (5.18), Icon Manager (5.17), Multi-Select and Bulk Editing (5.16). Added `builder/variable-fonts-and-text-styling.md` (5.7/5.8.1).
- Loop Filter modules already covered by the Post Filter pages (5.10); no new page needed.
- Not done: the 24 flagged settings on `divi-5-update-status.md` (the page is a feature-overview table; the release history page covers the changelog instead); screenshots; ~700 older TODO pages.

## 2026-11-04 (3) — Claude Code — divi_version tagging
- Set accurate `divi_version` (introduced-in, from the Help Center changelog) on 18 feature pages: Chart/Gravity/Payment/Imagely (5.11), Post Filter + Items (5.10), Grid Editor (5.9), Tooltip (5.8), Workspaces (5.7), Instagram Feed/Table of Contents (5.6), Timeline/SVG/Aspect Ratio (5.5), Variable Generator (5.4), CF7 Styler (5.3), Composable Settings (5.1), AI Agent (5.12).
- Triage of TODO pages: 738 pages carry TODO markers, 705 are AUTO-CREATED stubs (685 under docs/modules/), ~121 look like non-Divi-5 topics (Extra, Bloom, Monarch, Marketplace, billing/FAQ, hosting). Not bulk-enriched: no fabrication allowed, and a scrape-and-fill pass would reproduce the garbled-table problem.

## 2026-11-04 (4) — Claude Code — excluded 103 non-Divi-5 stub pages from the build via mkdocs.yml exclude_docs; build clean (only pre-existing missing-screenshot warnings).

## 2026-11-04 (5) — Claude Code — stub enrichment (tranche 1: Divi 5 modules, option groups, builder, courses)
- 9 parallel agents rewrote ~95 stubs from Help Center sources (own wording, TODO/AUTO-CREATED markers removed); a second wave of 5 agents rewrote 74 more core module and option-group pages (Heading, Button, Image, Woo set, Border/Spacing/Sizing/etc.) from their Divi 5 counterpart articles. 168 pages modified in total; `mkdocs build` clean apart from the known screenshot warnings.
- Wave 1 agents rewrote ~38 module pages from Divi 4 articles; caught before commit and reverted, then re-sourced (see insights).
- Held, no Divi 5 article found: Fullwidth Slider/Header/Map/Portfolio/Menu, Post Navigation, Hover Options, Filter and Blend Mode (04-research/held-no-divi5-counterpart.txt). Still TODO:      571 pages (mostly how-to and troubleshooting).

## 2026-11-04 (6) — Claude Code — stub enrichment tranche 2 (how-to / integrations)
- Resolved Divi 5 counterparts for the older how-to stubs via Help Center search: only 17 of 408 had one. Rewrote 16 how-to pages (email-optin connectors x9, Stripe link, PayPal button, Instagram token, recover content, tab-opened, footer, delete presets); 2 more held as Divi 4 (Menu module, accessibility).
- Removed two lines an agent added that the source did not state. Build clean.
-      555 TODO pages remain; ~390 are Divi 4-era how-tos/troubleshooting with no Divi 5 article (list: 04-research/remaining-todo.txt). Marketplace/promo pages held in 04-research/held-marketplace-promo.txt.

## 2026-11-04 (7) — Claude Code — excluded 452 TODO stubs from the build
- Added the remaining TODO-bearing pages (452) to `exclude_docs`; build clean, no broken links, none in the search index. The site now serves only enriched pages plus any that never carried TODO.
