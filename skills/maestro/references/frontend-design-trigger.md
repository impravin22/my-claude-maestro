# Frontend Design Trigger — Decision Matrix for Step 5

This reference governs when Step 5 runs the **design mockup substeps (5a–5c)** versus when it only runs the **checklist substep (5e)**. Owned by maestro Step 5; survives plugin version bumps because the canonical truth lives here, not inside the prose of `SKILL.md`.

---

## Goal

Stop maestro from shipping production frontend code without an approved visual artefact for any change that would surprise the user when they see the result. The mockup gate exists because:

1. Engineers (and LLMs) tend to under-estimate how much visual judgement a change requires
2. A throwaway HTML prototype is cheaper to iterate than a real Next.js page wired to real APIs
3. The user's "yes that's right" before code is written prevents the entire post-implementation rework loop

---

## Trigger Matrix

| Change type | 5a Direction | 5b Mockup | 5c Approval | 5d UI UX Pro Max | 5e Checklist |
|---|---|---|---|---|---|
| **New surface** — new page, route, or major component | Yes | Yes | Yes | If installed | Yes |
| **Significant redesign** — layout shift, new states, new interaction model on existing surface | Yes | Yes | Yes | If installed | Yes |
| **Style refresh** — palette change, typography overhaul, spacing rework on existing surface | Yes | Yes | Yes | If installed | Yes |
| **New variant of existing component** — new size/intent of an existing button, card, modal | Yes (light) | Yes (sketch ok) | Yes | Optional | Yes |
| **Component-level tweak** — className change, copy edit, prop rename, prop drilling fix | No | No | No | No | Yes |
| **Bug fix without visual change** — unbreak existing visual behaviour | No | No | No | No | Yes |
| **A11y-only fix** — add aria-label, fix focus order, fix contrast | No | No | No | No | Yes |
| **Test-only change** — add Vitest, Playwright, or Storybook coverage with no UI change | No | No | No | No | No |

If the answer is ambiguous, default to **Yes**. The user can always say "skip the mockup, just code it" — but the default must be safe.

---

## Design-system projects

Read this before the substeps. When the project has a governing design system, the system owns the visual vocabulary and the substeps change shape. A project has one only when both hold: its own tokens (colour, type, spacing, motion) live in the repo, and something enforces them, such as checks or lint rules that fail on a literal, or a design-system skill or plugin for that system. Stock shadcn/ui, Tailwind's defaults, Material or Bootstrap used as shipped are not a governing system, and a rule that only names one ("we use shadcn") does not make one. **When unsure, treat the project as having no system** and run 5a and 5b as written. Then:

- **5a picks composition, never vocabulary.** Palette, type roles, radius, spacing, shadows and motion come from the system's tokens. The direction names the pattern, the hierarchy, the layout, and the token or component that serves each choice. It never proposes a new hex, `oklch()`, font family or duration. In 5a, the style-direction list, the "concrete tokens" palette line, the typography-pairing line ("specific families") and the motion language apply only to projects without a system; with one, typography and motion name the system's type roles and motion tokens.
- **Every voice stays inside the system.** 5d (UI UX Pro Max) and the optional Taste and Transitions voices may suggest only the system's own tokens, roles and components. A suggestion for a new palette token, font pairing or spacing scale is a 5a ask to the user, never a refinement to apply.
- **A missing value is an ask.** When no existing token fits, stop and ask the user: name the closest token, why it does not fit, and the value you would add. Never an arbitrary literal.
- **5b is a local preview route, not a CDN prototype**, for any new-surface, redesign or style-refresh mockup (a new variant may still be a sketch or a Storybook story, per the artefact table). Build it with the system's real components (in Next.js, `app/preview/<ticket>/page.tsx`, outside any auth-wrapped layout, with a state switcher for hero, loading, empty, error and, where the surface completes an action, success, and one breakpoint). Keep `app/preview/` in `.gitignore` and delete the route once it is no longer needed. The Tailwind CDN prototype in the 5b artefact table is for projects without a system.
- **The anti-template ban reads against composition.** Using the system's restyled components is required, not a template smell. The ban still catches a default layout, flat hierarchy, or a stock component library passed off as the system. Depth, glow and texture come only from the system's sanctioned effects.
- **Both themes belong to the system.** Themes switch through tokens. A colour that needs a `dark:` variant means a token is missing, which is an ask, not a variant to add.

5c and 5e run unchanged; 5d runs within the voice rule above.

### ViewSonic design system: the bundled skill

Maestro bundles `elattar-uiux-design`, ViewSonic's UI/UX skill (vendored from `ViewSonic-Transformation/FDP-design-system`, MIT, Ayoub Elattar). Use it when the project is on the ViewSonic system: a `viewsonic-ui.config.json` or `.viewsonic-ui/` folder at the root, stylesheets that define the `--color-action-*` and `--color-value-*` ramps, or the user names the ViewSonic design system.

| Maestro step | What runs |
|---|---|
| 5a | Load `maestro:elattar-uiux-design`. Its steps 1 to 5 (detect the project, inventory, choose a pattern, ask before a new value, the thirteen-line design pass with its content, accessibility and UX lines) are the direction. The anti-template ban and the required qualities are judged through it. |
| 5b, 5c | The preview route above, built on the ViewSonic components. Explicit approval as always. |
| 5e | `uiux-checklist.md`, plus the skill's two hard rules: a description is always set smaller than its title, and every colour pair meets WCAG AA (AAA when configured) in light and dark. |
| 7 | The skill's step 6: tokens only, the state table, both themes. After each meaningful edit, its step 7: `run.mjs fast --changed`, fixing each BAD before the next TDD cycle; the after-edit hook, when the user has turned it on, flags invalid props and variants as the edit lands. Hook off (the default): no `run.mjs` check sees props or variants, whatever the skill's text says, and at `on` only variant values are checked; run the project's lint (`viewsonic/valid-variant`) and type check, and never report variant or prop validity from `run.mjs fast`. |
| 8 | The skill's steps 7 to 9: `run.mjs fast --changed`, the production build, `runtime-errors` on each changed route, then `full`, `shots`, `keyboard`, `ux`, `ux-flow`, `contrast` and `contrast-rendered` on the changed routes. Its honest-report rule feeds the Evidence Gate. |

The skill is a domain voice inside the maestro skeleton. Its steps replace maestro's generic content for these substeps, never maestro's gates: 5c approval, TDD, Step 6, the Evidence Gate and Step 8.5 all hold. Commands: `/maestro:uiux-setup`, `/maestro:uiux-check`, `/maestro:uiux-check-full`, `/maestro:uiux-review <route>`. The after-edit hook is off by default. The user may set `MAESTRO_UIUX_HOOK=on` (variant values only, no project code runs) or `full` (also loads the edited project's own `typescript`, so trusted repositories only) in their shell profile or user `~/.claude/settings.json`. Never set it for the user, and never in a project's settings.

---

## Substep Definitions

### 5a — Design direction

A short prose write-up that locks in all of:

- **Style direction** — pick exactly one from the worthwhile list (editorial / magazine, neo-brutalism, glassmorphism with real depth, light or dark luxury, bento, scrollytelling, 3D integration, Swiss / international, retro-futurism). **Banned non-directions:** "clean minimal", "modern", "professional", "simple", "elegant". These produce template output every time. If the natural answer feels like one of those, push harder — what is the *editorial voice* of this product? A reviewer-rating page is not a hotel booking. An OKR dashboard is not a marketing site.
- **Palette** — concrete tokens (`oklch(...)` or hex), not vague colour words. Justify each colour. Reference the project's existing palette tokens before introducing new ones.
- **Typography pairing** — specific families, weights, and the type scale (`h1: 48/52`, `p-md: 16/22`, etc.).
- **Layout strategy** — grid, bento, sidebar+canvas, scrollytelling, magazine, asymmetric. **Banned default:** centred single-column max-w-md card with icon → headline → body → CTA → secondary link. That is the canonical generic template; reject and re-pick if the proposed layout looks like that.
- **Motion language** — what motion is for (clarification, hierarchy, delight) and what motion is **not** for (decoration, distraction).
- **At least 2 precedents** — name a real product surface and the **specific element** you are borrowing from it. "Linear" is not a precedent. "Linear's command-bar density and keyboard hint chips" is. "Vercel" is not. "Vercel's dashboard split-pane with editorial-style empty states" is.

**Anti-template ban** (port of `web/design-quality.md`'s banned patterns):

- Default card grids with uniform spacing and no hierarchy
- Stock hero section: centred headline, gradient blob, generic CTA
- Unmodified Tailwind / shadcn / Material / Bootstrap defaults passed off as finished design
- Flat layouts with no layering, depth, or motion
- Uniform radius, spacing, and shadows across every component
- Safe gray-on-white styling with one decorative accent colour
- Dashboard-by-numbers: sidebar + uniform cards + generic charts with no point of view
- Default font stacks used without a deliberate reason
- Glows, gradient text, emoji as labels or icons, and all-caps labels with wide tracking, unless the direction put to the user at 5c names them or the project's design system sanctions them
- A small label above every heading
- Animation that never stops, loading indicators excepted

**Required qualities** — output must demonstrate at least four:

1. Clear hierarchy through scale contrast
2. Intentional rhythm in spacing, not uniform padding everywhere
3. Depth or layering through overlap, shadows, surfaces, or motion
4. Typography with character and a real pairing strategy
5. Colour used semantically, not just decoratively
6. Hover, focus, and active states that feel designed
7. Grid-breaking editorial or bento composition where appropriate
8. Texture, grain, or atmosphere when it fits the visual direction
9. Motion that clarifies flow instead of distracting from it
10. Data visualisation treated as part of the design system, not an afterthought

**Optional direction voices (if installed):** Taste can contribute direction candidates and Transitions the motion language. Both are **additive only**: their output still faces the anti-template ban, the required-qualities check and the 5c gate, and neither replaces `frontend-design` as the direction generator.

**Self-audit before moving to 5b:** open the design direction and ask "could a 2018 admin template ship this?" If yes, re-pick. If no, proceed.

This lives in the plan from Step 4 (or appended during Step 5a) — it must be visible to the user when they approve the mockup.

### 5b — Mockup artefact

A tangible thing the user can eyeball **before** any production code is written.

| Artefact | Use when | File location |
|---|---|---|
| **Single-file HTML prototype** with Tailwind CDN + realistic copy | New surface, significant redesign, style refresh, in a project **without** a design system | `proposed-<feature>.html` in repo root or `docs/mockups/<feature>.html` |
| **Local preview route** on the system's real components, with a state switcher | New surface, significant redesign, style refresh, in a project **with** a design system (see Design-system projects) | `app/preview/<ticket>/page.tsx` or the framework's equivalent, gitignored |
| **Annotated component sketch** in markdown (ASCII layout + copy + state list) | Small new components, new variants | Inline in the Step 4 plan |
| **Existing-page screenshot + redline overlay** | Refreshes of pages where the existing layout is mostly preserved | Attached to the plan, stored in `docs/mockups/<feature>/` |
| **Storybook story** | Component-level work in a project with Storybook configured | Storybook's tree, not a one-off file |

**Mandatory contents** of the mockup:

- Hero state (the default rendered state)
- Loading state (skeleton or spinner)
- Empty state (no data)
- Error state (failure UI with the actual error copy that will be shown)
- Success state, where the surface completes an action
- At least one responsive breakpoint (mobile if the design changes between breakpoints)
- Realistic copy from the actual product domain — **no lorem ipsum**

If the artefact is an HTML prototype, it must render in a browser without a build step (Tailwind CDN, no bundler) so the user can open it locally and judge it.

**Pre-approval self-check** (run before presenting to the user):

- [ ] Does the mockup avoid looking like a default Tailwind / shadcn / Material template?
- [ ] Are hover, focus, and active states drawn or specified — not implicit defaults?
- [ ] Is hierarchy expressed through scale contrast rather than uniform emphasis?
- [ ] Would this look believable in a real product screenshot, side-by-side with Linear, Vercel, Stripe?
- [ ] Does at least one element break the predictable grid (asymmetry, overlap, sidecar, a pinned column, etc.)?
- [ ] If the artefact supports both themes, do both light and dark feel deliberate?

If any of the first four checkboxes is "no", **regenerate the mockup before going to 5c**. Do not present a mockup that fails these checks. The point of the gate is to catch template output *before* the user sees it.

### 5c — Approval gate

Present the artefact to the user with the design-direction prose from 5a. Wait for explicit approval before proceeding to Step 6 (SECURITY) or Step 7 (IMPLEMENT).

**Acceptable approvals:**

- "yes" / "approved" / "go on" / "ship it" / "looks good"
- "yes but change X" — iterate on X, then re-confirm
- A specific diff request — apply, then re-confirm

**Not approvals:**

- Silence
- "I'll trust you" (push back politely; ask for one explicit yes/no on the artefact)
- "Whatever you think is best" (push back politely; the whole point is the user owns the visual judgement)

**Iteration limit:** if the artefact is in its 4th revision, stop and ask whether the design direction itself (Step 5a) was wrong, rather than continuing to tune the artefact.

### 5d — UI UX Pro Max refinement

Skip this substep if UI UX Pro Max is not installed.

If installed, invoke its skill on the approved direction from 5a/5c. Treat it as a **second opinion on style and palette**, not as a re-opening of the design direction. The user has already approved the direction in 5c — UI UX Pro Max can suggest *refinements* (different palette token, better font pairing, tweaked spacing scale) but cannot override the approved direction.

If UI UX Pro Max suggests a fundamental direction change, surface it to the user explicitly: "UI UX Pro Max recommends switching from editorial to brutalist because X. Stick with editorial, or pivot?" — and wait for an answer.

### 5e — Checklist

Always run, regardless of whether 5a–5d ran. Read `uiux-checklist.md` and run through every item against the **approved mockup** (or against the planned change if no mockup was generated).

This catches accessibility, responsive, and state-coverage issues that the mockup alone does not enforce. It is not optional for any frontend change that alters rendered output, however small; only test-only changes are exempt (see the matrix).

Key enforcement areas:

- **Visual design:** Tailwind tokens, spacing scale, typography, colour palette, dark mode
- **Accessibility (WCAG 2.1 AA):** keyboard navigation, focus, contrast, ARIA, semantic HTML, motion, touch targets
- **Component patterns:** shadcn/ui, composition, loading, error and empty states, responsive behaviour
- **Performance:** CLS, image optimisation, client component boundaries, bundle impact

Flag every violation against the mockup, fix the mockup, re-confirm with the user, then go to Step 6.

---

## Anti-patterns

These are common ways the design gate gets skipped or weakened. Do not do them.

| Anti-pattern | Why it fails |
|---|---|
| "It's just a small change" | The trigger matrix decides, not your gut. If the matrix says yes, run the gate. |
| "I'll mock it up while coding" | The whole point of 5b is the user sees the visual **before** code. A mockup-while-coding is a lie. |
| Lorem ipsum in the mockup | The user cannot judge visual hierarchy without realistic copy. |
| Skipping the empty/error state | Empty and error states are where most real-world UI fails. They are mandatory. |
| Asking the user "does this work?" without showing them the artefact | The artefact must be visible when you ask for approval. No verbal-only descriptions. |
| Treating UI UX Pro Max suggestions as gospel | The user approved the direction. UI UX Pro Max is additive, not authoritative. |
| Calling the style "clean minimal" / "modern" / "professional" / "elegant" | These are not directions. They are excuses to ship template output. Pick a real direction (editorial, brutalist, bento, scrollytelling, etc.). |
| Defaulting to a centred max-w-md card with icon → headline → body → CTA → secondary link | This is the canonical generic-template empty state. It looks like every shadcn starter. Break the layout. |
| Skipping `frontend-design` because "manual is faster" | Manual fallback is significantly more prone to template output. Install `frontend-design` (`/plugin install frontend-design@claude-plugins-official` (or get it bundled inside `example-skills@anthropic-agent-skills`)) for any non-trivial new-surface work. |
| Presenting the mockup before running the pre-approval self-check | The self-check exists because LLM-generated UI defaults to template patterns. Presenting an unaudited mockup wastes a 5c iteration. |

---

## Caveman-mode interaction

When the user is in caveman mode (terse fragments), the gate still runs — but the dialogue is shorter:

- 5a write-up: bullet list, no prose paragraphs
- 5b mockup: still required, still mandatory states
- 5c approval: "yes" / "no, change X" / "no, redo direction" — all valid

Caveman is a communication style, not a discipline-skip lever. The mockup gate runs every time it should run.
