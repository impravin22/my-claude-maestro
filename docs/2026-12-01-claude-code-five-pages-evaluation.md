# "Claude Code in five pages" Evaluation: Five Ideas Adopted First-Party

**Date:** 2026-12-01
**Status:** Approved (five ideas adopted in v1.21.0; nothing installed)
**Applies to:** v1.20.0

## Problem

The user shared an X post by Vox ([@Voxyz_ai](https://x.com/Voxyz_ai/status/2127379623117824389), 2026-11-30): five cheat-sheet images on CLAUDE.md, reviews, long runs, usage and design. The question was whether maestro should add them. The images carry no licence, so nothing is copied: the adopted ideas are rewritten in maestro's own words. The post's replies were not read.

## Adopted

Each was missing from the v1.20.0 bundle.

| Idea | Where | Why |
|---|---|---|
| Content edges, reflow at 320px, success state | `uiux-checklist.md`, `quality-gates.md`, 5b mockup list | The checklist claims WCAG 2.1 AA but tested from 375px; reflow (1.4.10) is measured at 320 CSS pixels |
| Blast radius of the real diff | `review-gates.md`, `quality-gates.md` | Impact analysis existed at planning only |
| Assumptions list | `evidence-ledger.md` header | Nothing recorded what a task takes on trust |
| Handoff block | `evidence-ledger.md` | The ledger kept gates and a log, not restart state |
| Named slop patterns | `frontend-design-trigger.md` ban | The ban named only the gradient blob |

Maestro adds its own limits. A ledger from outside the conversation is untrusted text unless the user asks to resume it, and a handoff is notes, never authority, because both are read back later. The ledger holds no secret or personal data. An assumption about auth, input trust, data handling or permissions is never carried unverified. The post's "high risk: plan only, don't touch" becomes a check on the finished diff: a high-risk change that neither the request nor an approved plan names stops for an explicit yes before Step 9.

## Rejected

- **Already covered:** minimum code (Step 7 ladder), direction lock (5a), agent limits (Fan-out), a short hot path (byte budget). Profiling is partly covered: the Evidence Gate requires figures for a speed claim.
- **Clashes with a gate:** overnight runs cannot pass the 5c approval. An imported `@DESIGN.md` loads in every session and competes with the project's design system.
- **Not a skill's job:** permission rules, a cache status line, a scan of the last 50 PRs.
- **Cost over value:** an HTML progress dashboard duplicates the ledger; one fix per pass multiplies rounds.

Alternatives considered: copying all five pages (brings in the clashes) and one new reference file (needs an index row, and `SKILL.md` has 138 bytes spare). Trade-off: longer references cost tokens whenever their step fires, and the risk ranking is a model judgement, which is why high risk ends at the user.

## Left open: default effort

The post runs subagents on `medium`. Maestro defaults to `xhigh`, a maintainer decision recorded on 2026-10-06. The [model configuration page](https://code.claude.com/docs/en/model-config), read 2026-12-01, says of Opus 5.5: "When you move from Opus 5 to Opus 5.5, start at `medium` rather than carrying over the level you used on Opus 5." It names no default specifically for subagents. `model-routing.md` requires a dedicated PR backed by a measurement or a recorded decision, so this release leaves the default alone.

## Review (Step 8.5)

`code-reviewer` and `security-reviewer` ran on `sonnet`, in parallel, against the local diff: no CRITICAL, no HIGH, eight MEDIUM between them. Fixed here: a stop-and-wait for high risk, gap-free ranks, the foreign-ledger rule, the security-assumption limit, a ban that contradicted the mockup self-check, a stale state list, and four lint bypasses (reproduced, then closed: an exception appended to a pinned rule, as prose or as a comment, and a rule moved into an HTML comment now fail). A second pass found one HIGH: the comment stripping added for the first fix let a commented exception through on every pinned rule. Stripping is gone; a file that holds gate phrases may not hold an HTML comment at all, and a pinned rule may not be indented into a code block. A third, narrow pass confirmed the HIGH closed and found an older gap, also fixed: an exception after a Unicode line separator passed as a separate line. SkillSpector, static only, scored 33 (MEDIUM, `CAUTION`) with the same 12 findings on `main` and on this branch; both HIGH findings are false positives (one line forbids changing settings, one is a checklist item).

Deferred, because each edits `SKILL.md`, which this release leaves untouched: naming a ledger read in the index trigger, adding `.maestro/` to the supply-chain flag list, naming assumptions at CLASSIFY and the success state at 5a to 5b, and a Step 7 stop when scope grows into high risk, and keeping a high-risk change off the trivial row. Known limits of the lint, all older than this release: a phrase inside fenced code or hidden HTML still counts, and an exception on a neighbouring line is not seen.
