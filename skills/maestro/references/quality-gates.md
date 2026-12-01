# Quality Gates

Every task must pass these gates before claiming completion. Sections tagged with a step belong to that step; untagged sections run at Step 8 VERIFY. Never tick a tagged item early: a box ticked before its step is evidence-free, which Step 8.0 forbids.

---

## Testing

- [ ] **Tests written** — every code change ships with tests; no exceptions
- [ ] **Python tests passing** — `uv run pytest tests/ -v` exits clean
- [ ] **TypeScript tests passing** — `npx vitest run` exits clean
- [ ] **Coverage adequate** — happy paths, error cases, boundary conditions, and null/undefined handling covered
- [ ] **Security tests included** — injection attempts, unauthorised access, malformed input tested where applicable
- [ ] **Tests are runnable** — no placeholder assertions, no TODO comments, no skipped tests without justification

## Linting

- [ ] **Python lint clean** — `uv run ruff check --fix .` reports no errors
- [ ] **Python format clean** — `uv run ruff format --check .` reports no changes needed (CI enforces this)
- [ ] **TypeScript lint clean** — `npm run lint` reports no errors
- [ ] **TypeScript types clean** — `npx tsc --noEmit` exits with zero errors

## Code Quality

- [ ] **Type annotations** — all new functions have full type annotations (Python type hints, TypeScript types)
- [ ] **No `any` types** — TypeScript code uses specific types, never `any`
- [ ] **snake_case for API fields** — TypeScript API interfaces use `snake_case` to match backend FastAPI
- [ ] **Descriptive naming** — no abbreviations unless universally understood; clear, descriptive identifiers
- [ ] **No magic values** — constants named and explained; no unexplained numbers or strings
- [ ] **Imports verified** — all new imports exist, function signatures match, types are consistent
- [ ] **No regressions** — re-read changed code once more; check for logical errors, off-by-one mistakes, edge cases
- [ ] **Evidence ledger current** — every gate's EVIDENCE filled from fresh output or explicitly abandoned with a reason (`references/evidence-ledger.md`; non-trivial engineering tasks only)
- [ ] **Every `yagni:` comment is complete** — names the real ceiling (e.g. global lock, O(n²) scan, naive heuristic) and the upgrade path; no gate on this checklist was skipped in the name of minimal code

## Solution Justification

- [ ] **Why this approach** — reasoning documented (performance, readability, maintainability, correctness, or pattern alignment)
- [ ] **Alternatives considered** — at least 2 alternative approaches listed
- [ ] **Alternatives rejected with reason** — each alternative has a concrete downside explained
- [ ] **Trade-offs stated** — any downsides of the chosen approach acknowledged upfront

## Style & Language

- [ ] **British English** — all prose, comments, commit messages, and documentation use British English spelling
- [ ] **Google style guides** — code follows Google Python Style Guide or Google TypeScript Style Guide
- [ ] **Commit messages** — conventional format: `fix:`, `feat:`, `refactor:`, `docs:`, `style:`, `test:`

## Visual Verification (Frontend Changes Only — Requires Playwright MCP)

Skip when no frontend file changed or no dev server is running. If the server is down, suggest the user start it (`npm run dev` or the project's equivalent); never start one silently. If the Playwright MCP is missing, say so once and write any claim about rendered UI as UNVERIFIED; tests, lint and types still apply.

- [ ] **Dev server running** — local dev server confirmed running before visual checks
- [ ] **Affected routes render** — every changed/added route loads without console errors
- [ ] **Interactive elements work** — buttons, forms, toggles, and navigation behave as expected
- [ ] **Responsive behaviour**: verified at 320px (reflow), 375px (mobile), 768px (tablet), 1280px (desktop) if layout changed
- [ ] **Accessibility tree** — no missing labels, broken focus order, or absent ARIA attributes detected via Playwright
- [ ] **Screenshots captured** — before/after screenshots taken for visually significant changes
- [ ] **The UI/UX checklist's closing group ran**: the "Before Calling It Done" items in `uiux-checklist.md` (production build, both themes in a browser, an honest report of what ran and what was skipped)
- [ ] **ViewSonic projects: the bundled checks ran**: on the ViewSonic design system, the `elattar-uiux-design` checks for Step 8 (listed in `frontend-design-trigger.md`) ran on every changed route, each BAD fixed and each SKIPPED reported as skipped

## Pre-PR Review (Step 8.5)

- [ ] **Blast radius ranked**: every changed interface traced to its callers by search; a high-risk change that neither the request nor an approved plan names stopped for an explicit yes
- [ ] **Reviewers dispatched** — `code-reviewer` always; `security-reviewer` when the diff touches auth, input handling, DB queries, uploads, LLM calls, secrets, or PII; language reviewers for single-language diffs
- [ ] **CRITICAL/HIGH clear** — both block Step 9; loop reviewers until clear
- [ ] **MEDIUM handled** — fixed where practical, otherwise deferred with the reason recorded for the PR description
- [ ] **SkillSpector adjudicated** — diffs that set the supply-chain flag only (agent instructions or agent config): static scan run, every HIGH/CRITICAL ruled real-or-false-positive by Claude, confirmed findings fixed or the artefact rejected

## PR Specialist Review (Step 10 Phase 1 — Requires PR Review Toolkit)

- [ ] **Code review clean** — `pr-review-toolkit:code-reviewer` reports no guideline violations
- [ ] **No silent failures** — `pr-review-toolkit:silent-failure-hunter` reports no swallowed errors or inappropriate fallbacks (toolkit absent, as under `--profile=core`: read every changed catch block, fallback and exit path by hand)
- [ ] **Test coverage adequate** — `pr-review-toolkit:pr-test-analyzer` reports no critical gaps
- [ ] **Code simplified** — `pr-review-toolkit:code-simplifier` applied where complexity was flagged (if applicable)
- [ ] **Type design sound** — `pr-review-toolkit:type-design-analyzer` approves new types (if applicable)
- [ ] **Comments accurate** — `pr-review-toolkit:comment-analyzer` confirms comment accuracy (if applicable)

## Memory (Optional — Requires claude-mem)

- [ ] **Observations captured** — claude-mem's `PostToolUse` and `Stop` hooks have written the session's key decisions, rejected approaches, and verification outcomes to the SQLite store so future sessions can retrieve them via `search` / `timeline` / `get_observations`
- [ ] **Hooks healthy** — claude-mem worker responds on `127.0.0.1:37777`; MCP server `claude-mem` appears under `/mcp` in Claude Code
- [ ] **No regressions in memory hooks** — if any edit modified `~/.claude/settings.json` or `~/.claude-mem/`, the five lifecycle hooks still fire correctly

## Extended Plugin Ecosystem (Optional — if the respective plugins are installed)

- [ ] **n8n-MCP healthy** — `claude mcp list | grep n8n-mcp` shows a running server (skip if n8n workflows are not in scope for this task)
- [ ] **VoiceMode healthy** — `claude mcp list | grep voicemode` shows a running server (skip unless voice conversations are being used)
- [ ] **UI UX Pro Max precedence honoured** — for UI/UX tasks, the `references/uiux-checklist.md` gate was applied before UI UX Pro Max style suggestions; style/palette choices are additive, not a replacement for accessibility/responsive/state-coverage gates
- [ ] **Skill collision review** — if Everything Claude Code is installed, confirm no user-scope skill fired ahead of a maestro/superpowers skill; prefer plugin-scope skills for the canonical workflow
- [ ] **LightRAG supplement** — if queried, the retrieved context was cross-checked against Context7's current-version docs (Context7 wins on API freshness when they disagree)

## Git Workflow (Steps 9 and 10)

- [ ] **On a branch** — changes are on a feature branch, not `main`
- [ ] **PR created** — pull request created with clear title and description
- [ ] **Never pushed to main** — verified changes are not on `main` branch

## DSPy-Specific (When Applicable)

- [ ] **configure_dspy()** — called at start of any function using DSPy modules (idempotent)
- [ ] **LM singletons** — using `get_dspy_fast_lm()`, `get_dspy_creative_lm()`, `get_dspy_validation_lm()`
- [ ] **dspy.context(lm=...)** — per-call LM overrides use context manager
- [ ] **dspy.asyncify(module)** — sync DSPy modules wrapped for async endpoints
- [ ] **Module singletons** — DSPy module instances at module scope, never per-request
- [ ] **ChainOfThought kept** — not switched to Predict unless explicitly requested
