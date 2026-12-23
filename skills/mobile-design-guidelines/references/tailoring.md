# Tailoring the mobile baseline

Tailoring turns the generic [baseline](baseline.md) into rules that fit one project. It is
not a questionnaire: settle what the evidence and earlier answers already settle, ask
only about material decisions that remain open, and stop when the page can be written
accurately.

## First-use routing

| Evidence | Path |
|---|---|
| No UI yet; mobile use expected | Greenfield: propose baseline rules, confirm material choices |
| Existing web UI, with or without mobile handling | Adoption: inspect, summarize observed mobile behavior, confirm intent and gaps |
| A new package within an established product | Inherit the global mobile page; record only package differences |
| Existing canonical mobile page | Incremental update; revisit only affected decisions |

A missing mobile page does not mean the product ignores mobile. A responsive layout,
viewport meta tag, or breakpoint configuration is evidence of existing decisions.

## What changes each baseline area

| Baseline area | Project facts that change it | Default when nothing is settled |
|---|---|---|
| Responsive or adaptive layout | An adopted adaptive design, separate device experiences, or a subdomain mobile site | One responsive layout at one URL |
| Design width | An adopted smallest design width | Design the base layout at 360 px; it must still work at 320 px (WCAG 2.2 Reflow) |
| Breakpoints | Existing breakpoint configuration (Tailwind theme variables or `screens`, CSS custom media, a component framework's breakpoints) | Tailwind CSS defaults: `sm` 640, `md` 768, `lg` 1024, `xl` 1280, `2xl` 1536 px |
| Typography | Type families, scale, and minimum sizes in design-guidelines | At least 16 px body text and form fields; lines of about 45–75 characters. The named typefaces are examples, not mandates |
| Contrast and accessibility | The adopted target and level in design-guidelines | WCAG 2.2 Level AA, recommended and confirmed through design-guidelines' accessibility rules |
| Navigation | Site depth, catalogue size, existing header and menu components | Short menu; key pages within two levels; key actions outside the hidden menu |
| Calls to action | Whether the surface has conversion actions (marketing, commerce, booking) or task actions (operational apps) | One primary action per view; a persistent bar only for actions needed throughout long pages |
| Touch targets | An existing project rule or component-library minimum | 44 × 44 CSS px, recorded as project policy: stronger than WCAG 2.2 Target Size (Minimum) at AA (24 × 24 CSS px, with exceptions) and equal to Target Size (Enhanced) at AAA |
| Forms | Existing form components and validation conventions in design-guidelines | Short forms, large labelled fields, tested by tap, scroll, and rotation |
| Pop-ups | Legally required consent or age gates; existing dialog conventions | Avoid; use in-line messages or non-blocking banners. A required consent prompt is a recorded exception, not a violation |
| Motion | Motion policy in design-guidelines | Static replacements for parallax and heavy scroll effects on mobile |
| Performance | Existing budgets, Core Web Vitals reporting, CDN and image pipeline | Useful content within 1–3 s on a mobile connection; modern image formats; lazy loading below the fold |
| Search visibility | Whether pages are public and indexed, or behind sign-in | Keep for public pages; mark not applicable for authenticated app screens, with the reason |
| Testing | Supported device and browser matrix; available real devices; existing performance tooling | Emulation while designing; real devices, throttled 4G and 3G, and outdoor light before launch |

Values the project has settled win over baseline defaults. When a baseline value is
stronger than the settled value (for example, 16 px body text against an adopted 14 px
for dense tables), present the difference and ask whether to adopt, scope, or decline
the stronger rule. Record the answer as a Decision; leave it in Open questions if
unanswered. Never present a proposed value as already implemented.

## Discovery questions

Start from what is supplied. Ask one to three questions per round, only where unresolved:

| Topic | Useful question | Decision it informs |
|---|---|---|
| Mobile scope | Which surfaces do people use on phones and tablets, and are any intentionally desktop-only? | Applicability and package deltas |
| Indexing | Are these pages public and search-indexed, or behind sign-in? | Whether the search-visibility section applies |
| Key actions | Which actions must stay reachable throughout long pages, if any? | Persistent action bar and header contents |
| Breakpoints | Greenfield only: adopt the Tailwind CSS defaults, or does the stack define its own? | Breakpoint table |
| Support matrix | Which devices, operating systems, and browsers must be supported and tested? | Mobile definition of done environments |
| Performance | Are there performance budgets or field metrics already tracked? | Performance targets and evidence |

When the user has no preference, propose the baseline default with its practical
consequence ("a bottom booking bar keeps the action in thumb reach on long service
pages"). Do not ask users to restate facts already recorded in design-guidelines.

Example: the design page already adopts WCAG 2.2 AA, Inter, and a compact operational
style for a booking product. Do not ask about contrast, type, or density. Ask whether
the public booking pages are indexed and whether "Book" must stay visible while scrolling.

## Existing-project adoption

Summarize observations with evidence before asking about intent:

- Viewport meta tag present, and whether it disables zoom (`user-scalable=no` or a
  `maximum-scale` limit). Disabled zoom conflicts with the baseline and with WCAG 2.2
  Resize Text; record it as a gap, not as policy.
- Breakpoint configuration and where it lives.
- Base text and form-control sizes.
- Sticky or fixed headers and bars, and whether they can obscure focused content.
- Hover-only menus, tooltips, or controls.
- Image formats, sizing, and lazy loading.
- Pop-ups or interstitials on entry.

An isolated oddity is not a mobile rule because it exists in code. Establish whether the
intended treatment is preserve, consolidate, or change, and keep known gaps in Open
questions without weakening the adopted rule.

## Accessibility criteria worth naming

Mobile rules overlap these WCAG 2.2 criteria. Name them in acceptance rules when the
adopted target includes them; verify thresholds, levels, and exceptions against the
[W3C Recommendation](https://www.w3.org/TR/WCAG22/) rather than restating them from memory.

| Mobile rule | Related criterion |
|---|---|
| Content still works at 320 CSS px without two-dimensional scrolling | 1.4.10 Reflow (AA) |
| Users can zoom and enlarge text | 1.4.4 Resize Text (AA) |
| Layout works in both orientations | 1.3.4 Orientation (AA) |
| Tap target size and spacing | 2.5.8 Target Size (Minimum) (AA); 2.5.5 Target Size (Enhanced) (AAA) |
| Gestures have simple alternatives | 2.5.1 Pointer Gestures (A); 2.5.7 Dragging Movements (AA) |
| Content revealed on hover or focus is dismissible, hoverable, and persistent | 1.4.13 Content on Hover or Focus (AA) |
| Nothing depends on hover | No single criterion: keyboard access is 2.1.1 Keyboard (A); reachability by tap is project policy |
| Sticky headers and action bars never entirely hide the focused component | 2.4.11 Focus Not Obscured (Minimum) (AA); no part hidden is 2.4.12 Focus Not Obscured (Enhanced) (AAA) |

These criteria support the mobile rules; they are not the whole standard. Accessibility
target, scope, and conformance language follow design-guidelines' accessibility reference.
