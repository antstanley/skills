---
name: mobile-design-guidelines
description: Add mobile design guidelines to a canonical spec set — mobile-first layout, breakpoints, touch targets, navigation, calls to action, forms, performance, and mobile acceptance testing for web pages and web apps used on phones and tablets. Use for "add mobile design guidelines", "make the spec mobile-first", "mobile guidelines for the spec", "responsive design rules for phones", "record mobile acceptance evidence", or when spec-creator includes a mobile-design-guidelines page. Tailors a generic baseline to the project, producing .specs/mobile-design-guidelines.md or a thin per-package delta. Defers to design-guidelines where they overlap. Does not implement or redesign the UI.
---

# Mobile Design Guidelines

Write the mobile discipline that humans and agents use to build web surfaces that work on
phones and tablets. This is a companion to `design-guidelines`, at the same level in the
canonical spec set. Read [spec-creator](../spec-creator/SKILL.md) for its header, voice,
layering, and closing-block conventions, and [design-guidelines](../design-guidelines/SKILL.md)
for the policy/implementation/enforcement distinction this skill reuses. This skill owns
the mobile page; design-guidelines owns shared visual and interaction design; spec-creator
owns the wider spec set. Run inline on the session model.

## Scope and authority

The page records adopted mobile rules for web pages and web apps that people use on
phones and tablets: layout and breakpoints, content priority, typography and readability,
navigation, calls to action, touch interaction, forms, interruptions and motion,
performance, mobile accessibility, search visibility, and mobile acceptance testing.

The starting point is the generic baseline in [references/baseline.md](references/baseline.md).
It is a default, not a mandate. Tailor it to the project with
[references/tailoring.md](references/tailoring.md): keep rules that apply, adapt values the
project has already settled, and omit or mark not applicable the rules that do not fit,
with a reason. Never paste the baseline verbatim as the canonical page.

Authority on overlap:

- `.specs/design-guidelines.md` governs where the two pages overlap: brand, palette,
  type families, accessibility target, motion policy, and shared interaction conventions.
  The mobile page references those decisions and adds mobile detail; it does not restate
  or silently override them.
- An existing project decision (breakpoint system, minimum text size, target size,
  performance budget) takes precedence over a baseline value. If the baseline is stronger
  or the two conflict, surface the difference and resolve it explicitly as a Decision or
  an Open question. Do not weaken an adopted rule to match a bug, and do not adopt a
  baseline value over a settled project value without confirmation.

Apply the same three-way distinction as design-guidelines: **adopted policy** (a settled
mobile rule), **observed implementation** (breakpoints, viewport meta, components verified
in this branch), and **enforcement** (a check or command verified to exist). Known gaps go
in the closing Open questions. Proposed screen changes follow spec-creator's change-spec
workflow; writing mobile guidelines does not implement them.

### When the page applies

| Surface | Action |
|---|---|
| Web pages or web apps used on phones or tablets | Write or update the mobile page |
| One package confirmed as desktop-only (for example, an internal console) | Skip that package; record the reason as a Decision in its package overview or design delta, never in a global page |
| A whole product confirmed as desktop-only | Skip; the reason belongs in design-guidelines' closing Decisions, which that skill or spec-creator records |
| Backend-only library or service | Skip; do not ask mobile questions |
| Native iOS or Android apps | The baseline is web-specific. First explain that and that native mobile concerns belong in design-guidelines with platform guidance. Write this page only if the user still wants it after that explanation; keep platform-neutral rules, drop web-only rules (one URL, breakpoints, search visibility), and verify platform values from official sources |
| Hybrid app with web content in a native shell | Apply web rules to the web content; native chrome follows platform guidance |

### Evidence-only requests

For "record mobile evidence" or "capture mobile acceptance results", use
[the design evidence record](../design-guidelines/references/evidence-template.md) against
the adopted `Mobile definition of done` and applicable package deltas. Record device or
emulator, orientation, and network profile in its environment table. Do not rerun
tailoring or rewrite the canonical page. Design drift reviews belong to
[spec-reviewer](../spec-reviewer/SKILL.md).

## Workflow

### 1 — Locate the spec set and inspect the project

Read `.specs/README.md`, `.specs/design-guidelines.md` and its package deltas,
`.specs/development-guidelines.md`, package overviews, and any supplied brief. Inspect
evidence that settles mobile facts: the viewport meta tag, breakpoint configuration
(Tailwind `--breakpoint-*` theme variables or `screens`, CSS custom media, framework
config), base font size and form-control sizes, navigation and header components,
sticky or fixed elements, image pipeline and formats, lazy loading, performance budgets
or Core Web Vitals reporting, and any device or browser support matrix. Use available
browser tools for narrow-viewport renders when relevant; if only source is available,
state that rendered behavior on devices remains unverified. Do not install tools or
start a redesign to document the project.

Choose placement using the existing spec layout:

- Shared rules live at `.specs/mobile-design-guidelines.md`, scoped `Repo-wide`, beside
  `.specs/design-guidelines.md`.
- Genuine package differences live in a thin delta. Reuse an existing package mobile or
  design page; otherwise use `.specs/<package>/specs/NN-mobile-design.md` with the next
  suitable reading-order number. It opens with a Read first link to the global mobile
  page and contains only deltas, such as a marketing package's persistent booking bar
  or an admin package confirmed as desktop-only.
- Screen-specific layouts and flows belong in feature specs. The guidelines define
  reusable mobile conventions rather than enumerating every screen.

### 2 — Tailor the baseline and confirm decisions

Read [references/tailoring.md](references/tailoring.md). For each baseline area, decide
whether it applies, which project facts change it, and whether a decision is still
material and unresolved.

- **Inherit first.** Reuse the accessibility target, type families, palette, motion
  policy, and discovery answers already recorded in design-guidelines or established
  in the session. Do not ask about them again.
- **Inspect, then ask.** For an existing project, summarize what the evidence shows
  (for example, "breakpoints are Tailwind defaults; body text is 14 px; the header is
  sticky; product images are unsized JPEGs") before asking about intent.
- **Ask small rounds.** Ask one to three questions at a time, and only about material
  decisions the evidence cannot settle: which surfaces are used on phones, whether pages
  are public and indexed, which actions must stay reachable on long pages, the
  breakpoint system for a greenfield project, and supported devices and browsers.
- **Summarize.** Before writing, state a short summary separating adopted rules,
  baseline rules being proposed, observed implementation, conflicts with existing
  decisions, and known gaps. Ask for confirmation only of material decisions that remain
  unresolved. If the user has approved the direction or delegated the choices, state the
  summary and proceed. Do not treat silence as agreement.
- **Subsequent use.** Read the established mobile page and ask only about material
  changes. Do not rerun onboarding or replace settled rules unprompted.

### 3 — Author the page

Read [references/page-template.md](references/page-template.md) and select applicable
sections. Resolve the owner and date from session and repository context. Follow the
standard Status/Date/Owner/Scope header and closing Assumptions/Decisions/Open questions.

- Open with a Read first link to design-guidelines when that page exists. When it does
  not and visual surfaces are in scope, say so in Open questions; when invoked by
  spec-creator, design-guidelines runs first.
- State rules as observable consequences a builder can check: "the page never scrolls
  sideways at any width down to 320 CSS px", not "mobile-friendly layout".
- Record breakpoints by the project's actual names and values, linking the authoritative
  configuration. For greenfield projects with no settled system, the baseline proposes
  the Tailwind CSS defaults; adopted only once confirmed or delegated.
- Distinguish standard accessibility criteria from stronger project policy. The baseline's
  44 × 44 CSS px target exceeds WCAG 2.2 Target Size (Minimum) at Level AA (24 × 24 CSS px,
  with spacing and other exceptions) and matches Target Size (Enhanced) at Level AAA;
  record it as a project policy, not as an AA requirement.
- Keep search-visibility rules only for public, indexed pages. Keep calls-to-action and
  persistent action bar rules only where the surface has such actions.
- For greenfield projects, the page establishes confirmed policy and explicitly says the
  UI, breakpoint configuration, and enforcement are not implemented. Do not fabricate
  configuration files, budgets, device labs, or passing checks.

### 4 — Define mobile acceptance and expose gaps

Write a `## Mobile definition of done` with requirements that apply to UI tasks on
mobile-used surfaces. Each requirement names the surface and state, the expected
behavior, and the evidence type. Draw from the baseline's testing section, selecting only
what applies:

- Render at 360 CSS px and at each adopted breakpoint with representative long content;
  confirm a single column in priority order and no sideways page scrolling. Also check
  320 CSS px for lost content or functionality (WCAG 2.2 Reflow).
- Inspect tap targets and spacing on the changed controls against the adopted size rule.
- Confirm nothing the task adds depends on hover.
- Rotate the device or emulator on changed journeys; confirm nothing breaks.
- Load the changed page on a throttled connection; record load, input responsiveness,
  and layout shift with the project's existing tooling, named only after verifying it.
- Exercise changed forms by tapping, scrolling, and rotating.
- Before launch of a major surface, test on real devices across the supported matrix.

Use the evidence labels from design-guidelines: `verified`, `failed`, `not tested`, or
`not applicable` with a rationale. Record revision, device or emulator, operating system,
browser, viewport, orientation, and network profile as relevant. Emulation is not a
real-device result; label each honestly. Missing evidence stays `not tested`. Use
[the design evidence record](../design-guidelines/references/evidence-template.md) for
requested acceptance capture. Planned automation goes in Open questions.

### 5 — Cross-link and hand off

When invoked independently, update `.specs/README.md` to index the global page and any
package delta. In either mode, when design-guidelines exists, add a one-line pointer to
the mobile page in its Adaptation and accessibility section (or equivalent), without
moving any design-guidelines rule. Preserve dependency direction: package pages link to
globals; global pages never depend on package pages. Verify relative links from their
actual file locations.

When invoked by spec-creator, reuse its scope, owner, date, and discovery answers, and
return the page paths, adopted decisions, unresolved questions, and gaps to its Phase 4
cross-link pass. Do not ask the same questions again.

Run the [spec-creator checklist](../spec-creator/references/checklist.md). Tell the user
what was written, which baseline rules were adapted or omitted and why, what evidence was
inspected, and what remains unverified. Offer a change spec for surfaced implementation
work under spec-creator's rules; do not create it as a side effect.

Downstream, spec-planner reads `Mobile definition of done` alongside `Design definition of
done` for UI tasks on mobile-used surfaces. The authoring skill does not change the UI.

## Supporting references

- [baseline.md](references/baseline.md): the generic mobile rule set this skill tailors.
  Read before tailoring.
- [tailoring.md](references/tailoring.md): which project facts change each baseline area,
  discovery questions, and conflict handling. Read before discovery.
- [page-template.md](references/page-template.md): adaptable page structure, package delta,
  and examples of accurate claims. Read before authoring.
