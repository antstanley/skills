# Mobile-design-guidelines page template

Select relevant sections; remove instructional placeholders from the output. Omit a
section that does not apply, or keep a one-line "Not applicable: <reason>" when a reader
would otherwise expect it (for example, search visibility on a signed-in app). Do not
restate rules design-guidelines already owns; link them.

```markdown
# Mobile Design Guidelines

**Status:** Draft · **Date:** YYYY-MM-DD · **Owner:** <human owner> · **Scope:** Repo-wide

Read first: [design guidelines](design-guidelines.md). That page governs where the two
overlap; this page adds mobile detail.

<Which surfaces are used on phones and tablets, which are desktop-only, and what mobile
discipline the project adopts. For a greenfield project, state that the UI, breakpoint
configuration, and enforcement are not yet implemented.>

## Context and authority

| Source | Authority | Evidence scope |
|---|---|---|
| <link to breakpoint configuration> | <breakpoint names and values> | <what was inspected> |
| <link to viewport meta / layout root> | <zoom and viewport behavior> | <revision or scope> |
| <design-guidelines.md> | <accessibility target, type, palette, motion> | <inherited> |

## Principles

| Adopted principle | Consequence for mobile design |
|---|---|
| Mobile first | <the 360 px layout is designed before wider layouts> |
| <project-specific principle> | <observable rule> |

## Layout and breakpoints

<Responsive or adopted adaptive approach; smallest design width; single-column priority
order; sideways-scroll rule; collapsed secondary content.>

| Breakpoint | Minimum width | Typical devices | Source |
|---|---|---|---|
| (none) | 0 | Phones in portrait (design from 360 px; works at 320 px) | <config or "adopted, not implemented"> |
| <name> | <value> | <devices> | <source> |

## Content, typography, and readability

<Content parity and priority; minimum body and form text size; line length; zoom; critical
details. Reference type families and contrast in design-guidelines.>

## Navigation and calls to action

<Menu depth and collapse; key actions kept visible; header behavior; primary action per
view; persistent action bar, if adopted, and which actions it holds; tap-to-call.>

## Touch interaction and forms

<Target size and spacing (state whether it is project policy or a standard minimum);
thumb reach; edge gestures; no hover dependence; tap feedback; form length and fields.>

## Interruptions, motion, and performance

<Pop-up policy and recorded exceptions; mobile motion replacements; layout-shift rule;
load target, image formats and sizing, lazy loading, tracked metrics. Name budgets and
tooling only after verifying they exist.>

## Accessibility on mobile

<Inherited target from design-guidelines and the mobile-relevant criteria (reflow, resize
text, orientation, target size, pointer gestures, hover/focus content, focus not obscured),
using the criteria table in tailoring.md. Separate stronger project policies from standard
minima.>

## Search visibility

<Public, indexed pages only: one URL, content and metadata parity. Otherwise "Not
applicable: <reason>".>

## Mobile definition of done

| Requirement | Scope and expected result | Evidence | Existing enforcement |
|---|---|---|---|
| Layout reflow | <changed screens at 360 px and each breakpoint: single column, no sideways page scroll; no loss at 320 px> | Rendered check at each width | <verified command or manual review> |
| Tap targets | <changed controls meet the adopted size and spacing> | Rendered inspection | <...> |
| No hover dependence | <everything revealed on hover is reachable by tap> | Touch interaction check | <...> |
| Rotation | <changed journeys survive portrait and landscape> | Device or emulator check | <...> |
| Performance | <changed page meets the adopted load target on a throttled connection> | Measurement with named tooling | <...> |

<Evidence labels: verified / failed / not tested / not applicable (with rationale). Record
revision, device or emulator, OS, browser, viewport, orientation, and network profile.
Emulation is not a real-device result. Missing evidence remains not tested.>

## Assumptions and open questions

**Assumptions**

- <Facts the discipline relies on, or (None at this stage.)>

**Decisions**

- *<label>.* **<adopted choice>.** <Why it fits; note where it departs from the baseline.>

**Open questions**

- *<gap>.* <Known implementation/evidence gap and the question about resolving it.>
```

## Examples of accurate claims

- **Policy:** "Body text is at least 16 px on every surface."
- **Implementation:** "The root font size is set to 100% in the linked global stylesheet."
  Write this only after verifying the file and value.
- **Enforcement:** "The visual test command renders checkout at 360 and 768 px." Name the
  real command only after inspecting it.
- **Gap:** "The viewport meta tag sets `maximum-scale=1`, which blocks zoom. Which change
  removes it?" Keep this in Open questions and report it.
- **Departure from baseline:** "*Touch targets.* **36 × 36 CSS px in the dense admin
  tables.** Confirmed by the owner for desktop-first staff use; still above the WCAG 2.2
  AA minimum of 24 × 24." Record departures as Decisions with their reason.

For a greenfield page, Tailwind default breakpoints can appear as adopted policy, but a
nonexistent configuration file must not appear as their implementation source.

## Package delta

Use an existing package mobile or design page, or `NN-mobile-design.md`, with the same
header and closing block. Open with a resolving link such as:

```markdown
Read first: [global mobile design guidelines](../../mobile-design-guidelines.md).
This page records the storefront's persistent booking bar and image budget.
```

The relative link above is for `.specs/<package>/specs/NN-mobile-design.md`; adjust it
for other layouts. Include only scoped differences and their rationale. Shared rules stay
inherited; a local preference does not silently override a global rule. A package
confirmed as desktop-only records that as a Decision in its package overview or design
delta, not in a global page.
