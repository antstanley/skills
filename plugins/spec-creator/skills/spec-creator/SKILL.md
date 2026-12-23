---
name: spec-creator
description: Create, expand, or change formal design specifications for an app, package, or codebase. Triggers on "create/write a spec", "document the design", "promote to a global spec", or proposing/merging a change spec ("draft a change spec", "RFC for X", "merge the change spec"). Output is a numbered, layered directory of markdown plus a JSON Schema sidecar (repo-wide globals + per-package specs); a change spec is a single document under .specs/changes/. To plan a spec's implementation, use spec-planner; to build that plan, use spec-builder.
---

# Spec Creator

A skill for writing canonical design specifications: numbered, layered, cross-linked markdown that defines what exists in the current branch.

## Host tools

Use the host's available skill-invocation tool, or read and follow the companion's
`SKILL.md` when no such tool exists. Claude-specific `Workflow` examples apply only
where that tool is exposed. In Codex, use the available agent-spawn capability for
required delegation and the actual host schema; inherit the session model unless
an override is authorized. Use available user-input tools or ask directly when
clarification is needed. Missing tools do not waive independent-review requirements.

## Core principle

**A spec is the canonical definition of what exists in the current branch.** Not a plan, not a wishlist, not an MVP cut. Body sections describe code that is checked in. Aspirational content — "to be tuned later", "deferred", "next iteration" — lives **only** in the closing `Assumptions / Decisions / Open questions` block of each page.

If something the spec describes does not exist in the code, that's a **divergence**. Flag it; do not paper over it with "deferred at MVP". Plans to resolve divergence are a separate workflow handled by other skills.

This rule shapes every section. A `Routes` section lists routes that exist. A `Plugins mounted` section lists plugins that the app actually mounts. A `Database shape` section describes the schema of the IndexedDB store as it is, not as it will be.

Guidelines pages have a narrow **policy distinction**: an adopted development or design
rule is itself a current contract, even before all code conforms. Label implementation
and enforcement claims separately and verify them against the branch. Unconfirmed choices
remain in Open questions; known conformance gaps are reported there without weakening the
adopted rule. This permits greenfield policy, not invented UI or tooling.

## Relationship to companion skills

spec-creator is the head of a spec pipeline and the hub its siblings build on:

- **development-guidelines** (this plugin) writes the `development-guidelines.md` page of the spec set. Phase 3 invokes it rather than hand-writing that page.
- **design-guidelines** (this plugin) writes `.specs/design-guidelines.md`, with greenfield discovery or evidence-first adoption of an existing interface. Phase 3 invokes it for applicable visual surfaces.
- **mobile-design-guidelines** (this plugin) writes `.specs/mobile-design-guidelines.md`, tailoring a generic mobile baseline (layout, breakpoints, touch, navigation, performance, mobile testing) to web surfaces used on phones and tablets. Phase 3 invokes it after design-guidelines, which governs where the two overlap.
- **spec-reviewer** (this plugin) reviews the specs this skill produces — a change spec against the canonical spec, a canonical spec against the code, or a change spec against the code. Invoke it after drafting a change spec, on suspected drift, or before a merge.
- **spec-planner** (the `spec-planner` plugin) turns a finished spec into a buildable, dependency-ordered plan; **spec-builder** (the `spec-builder` plugin) then implements that plan. When the user asks "and how do we build this", point them downstream — spec-planner, then spec-builder.

The companions follow this skill's conventions and do not restate them.

## Model & effort

This plugin's five skills run **inline**, so there is no dispatch to pin a model to — they
run on **whatever model the session is on**. They differ in how much they ask of it: spec
authoring, design and mobile discovery, and the `spec-reviewer` passes are reasoning-heavy and want a capable model;
`development-guidelines`, being templated assembly, does not need the ceiling. Treat those as
considerations when you pick what to run the session on, not fixed defaults; an explicit
request overrides. See [`references/model-policy.md`](references/model-policy.md) for the
rationale and how to run `spec-reviewer` as an enforced `Workflow` sub-agent if you want one.

## When to apply this skill

- User asks to create a new spec ("spec out X", "write design docs for Y").
- User asks to extend an existing spec set with a new app or component.
- User asks to **promote** content from a per-package spec to a repo-wide global spec ("make this cross-cutting", "this should apply to every app").
- User asks to **layer** a per-package spec on top of an existing global spec ("add an editor-specific arch spec that builds on the global one").
- User points at another project's specs as a template ("use ../kleya/specs as a template", "follow the same shape as the editor specs").

Skip if the request is for a `README`, a runbook, a tutorial, an API reference, or any prose-first doc. Specs are about structural design — entities, lifecycles, contracts, conventions — not how-to walkthroughs.

## Workflow

The skill is a four-phase process. The phases are sequential; don't skip the investigation. The bulk of the value of a good spec comes from the *understanding* the writer has of the code before they write a word.

### Phase 1 — Investigate

Before writing anything, build the understanding:

1. **Read any template the user pointed at.** If the user said "use ../foo/specs as a template", read every file in that directory top to bottom. Capture the file naming, header format, section conventions, and any sidecar files (JSON schemas, asset bundles).
2. **Read existing notes.** Look in `.specs/<package>/`, `.specs/`, `README.md` files, `CHANGELOG.md`. Don't reinvent what's already documented; extend or formalize.
3. **Read the actual code.** Walk the package(s) the spec covers. Read entry points, key modules, route handlers, store/state files, configuration. Note what exists, what doesn't, and what's load-bearing.
4. **Read existing specs in the same repo.** If `.specs/` or `.specs/<other-package>/specs/` already exists, read them. Match the shape and the cross-link style.
5. **Identify the layering.** Decide which content belongs at the **global** layer (`.specs/`) versus the **per-package** layer (`.specs/<package>/specs/`). See [§Layered structure](#layered-structure) below.

The investigation phase often reveals divergence (the code doesn't match a previous doc, or two apps disagree on the same convention). Flag these to the user before writing — the spec should describe one consistent reality.

### Phase 2 — Plan the structure

Sketch the file set before writing. Specs use **flexible numbered files** — the numbering is a reading order, not a schema. Pick a set that matches the project's surface area.

A typical small app:

```
00-overview.md
01-domain-model.md
02-app-shell.md
03-runtime.md            (e.g. editor runtime, query engine)
04-persistence-and-export.md
05-design-system.md      (link to global)
06-architecture.md       (link to global)
07-development.md        (link to global)
canonical-types.schema.json
```

A more complex app might split further: `02-routes.md`, `03-api-contract.md`, `04-storage.md`, `05-jobs.md`, `06-auth.md`, `07-design-system.md`, `08-architecture.md`, `09-development.md`. Numbering is local to the directory; the global layer has its own (or no) numbering.

Always include:
- An **overview** (`00-overview.md`).
- A **domain model** for any spec describing more than one entity.
- A **canonical-types schema** sidecar (`canonical-types.schema.json`) for any spec that has typed entities, even small ones.

Always include if applicable:
- An **architecture / package layout** page.
- A **development guidelines** page.
- A **design guidelines** page for human-facing visual surfaces; skip automatic creation for backend-only scope. Reuse an existing global page and add only genuine package deltas.
- A **mobile design guidelines** page for web surfaces used on phones and tablets; skip it for backend-only scope, confirmed desktop-only surfaces, and native apps (whose mobile concerns belong in design guidelines). Record a desktop-only or native skip as a Decision in design guidelines, or in the package overview when only one package is affected.

For the global layer (`.specs/`), the typical set is:
- `architecture-principles.md`
- `development-guidelines.md`
- `design-guidelines.md` (when visual surfaces are in scope)
- `mobile-design-guidelines.md` (when web surfaces are used on phones or tablets)
- `canonical-types.schema.json` (shared types only — `Id`, `Timestamp`, `Url`, common envelopes)

### Phase 3 — Write

For each file, follow the conventions in [§File conventions](#file-conventions) and [§Section conventions](#section-conventions) below.

Write one file at a time. Cross-link as you go. Keep an internal map of "claims that need a Decision entry at the bottom" — every non-obvious choice ends up in the closing block.

When the file set includes a `development-guidelines.md` page, **invoke the companion `development-guidelines` skill** (via the Skill tool) instead of writing it by hand. It resolves the repo's languages and coding style and assembles the page from per-language templates, then hands back here for Phase 4.

When the file set includes design guidelines, **invoke the companion
`design-guidelines` skill** (via the Skill tool, or read and follow its
[SKILL.md](../design-guidelines/SKILL.md) when that tool is unavailable). Reuse discovery
answers already established in the session. It asks focused greenfield questions or
inspects and confirms an existing design, summarizes the direction, and returns the page
for Phase 4. Do not silently impose a visual identity during spec authoring.

When the file set includes mobile design guidelines, **invoke the companion
`mobile-design-guidelines` skill** after design-guidelines (via the Skill tool, or read
and follow its [SKILL.md](../mobile-design-guidelines/SKILL.md) when that tool is
unavailable). It inherits the design page's decisions, tailors its mobile baseline to the
project, asks only about unresolved mobile decisions, and returns the page for Phase 4.

If the spec layers on a global spec (e.g., per-package architecture builds on `.specs/architecture-principles.md`), open with a one-paragraph **Read first** pointer rather than restating the global rules. See [§Layered structure](#layered-structure).

### Phase 4 — Cross-link

This phase is mandatory and easy to skip — every iteration of this skill has missed at least one of the steps below when not made explicit. Treat each as a checkbox before declaring the spec done.

1. **Update `.specs/README.md`** (creating it if absent) to index every spec file and directory you created or moved. This includes:
   - Any new **global** spec file (e.g., a new `.specs/foo.md`) — add it to the global-specs list.
   - Any new **per-package** spec set (e.g., `.specs/<package>/specs/`) — add the app to the per-package section.
   - This is non-optional. A new spec that the index doesn't reference is invisible to anyone scanning the doc tree. If you wrote a new file at `.specs/<name>.md` or under `.specs/<package>/specs/`, the very next edit is `.specs/README.md`.
2. **Update `.specs/<package>/README.md`** for per-package specs — open with a pointer to the global specs at `.specs/`, then list the per-package spec set.
3. **Verify every internal link** (`(other-spec.md)`, `[…](../specs/foo.md)`) resolves to a real file.
4. **Verify every `canonical-types.schema.json` entity** referenced in prose actually exists in the schema (and vice versa — every schema entity is described somewhere in prose).
5. **Re-read the closing block** on every page. If you find yourself in step 5 and any page is missing an `Assumptions and open questions` section, add it before declaring done. The closing block is mandatory; even `(None at this stage.)` under a heading counts.
6. **Offer change specs for deferred items.** Collect the deferred work the spec surfaced — Open questions and any Decision that names a planned-but-absent change. If there are any, ask the user whether they want a change spec drafted for them (one per coherent change), so the deferred work has a home outside the canonical body. If yes, draft each per [§Change specs](#change-specs) and [`references/change-specs.md`](references/change-specs.md). If no, leave them in the Open questions blocks. Do not create change specs without asking.

Do not declare the spec complete until all six steps are done. The checklist at [`references/checklist.md`](references/checklist.md) has the full pre-handoff verification.

## File conventions

### Naming

- Per-package specs: numbered `NN-name.md`, two-digit prefix, kebab-case suffix. Number is reading order; pad with leading zero.
- Global specs: kebab-case names, no numbering — they're standalone reference docs (`architecture-principles.md`, not `01-architecture-principles.md`).
- JSON Schema sidecar: `canonical-types.schema.json` (Draft 2020-12).

### Frontmatter / header

Every spec file (markdown only — not the JSON Schema) opens with:

```markdown
# <Title>

**Status:** Draft · **Date:** YYYY-MM-DD · **Owner:** <Name>
```

The status is `Draft`, `Implemented`, or `Deprecated`. The date is the spec's last meaningful revision (today's date for new specs). The owner is the human accountable for the spec's correctness.

For specs with explicit scope, add `· **Scope:** Repo-wide` (global) or `· **Scope:** apps/editor` (per-package). Scope is optional; include it on global specs and on per-package specs that share a name with a global one.

### Closing block

Every spec file closes with `## Assumptions and open questions`, divided into three subheadings — **Assumptions** (facts the spec relies on but does not control), **Decisions** (`*Item.* **Choice.** rationale`), and **Open questions** (or `(None at this stage.)`). This block is the **only** place aspirational, "to be tuned", or hypothetical content belongs; the body of every spec page describes what is. The full worked block is in [`references/voice-and-decisions.md`](references/voice-and-decisions.md).

### Length

Aim for spec files between 100 and 300 lines of markdown. Above 300 lines, consider splitting (a spec that mixes routes + storage + design probably wants three files). Below 50 lines, consider merging (a sub-section, not its own page).

The `architecture-principles`, `development-guidelines`, `design-guidelines`, and `mobile-design-guidelines` pages are the common exceptions — they tend to be longer because they hold many cross-cutting decisions.

## Section conventions

Each page type has a characteristic section set. **Full skeletons live in [`references/section-templates.md`](references/section-templates.md)** — read it when you need a starting point for a specific page; don't reproduce them from memory. The essentials and the rules that aren't in the templates:

- **`00-overview.md`** — the entry point; a reader should grasp the whole system from this page alone. Sections: Problem · Goals · Non-goals · System shape (ASCII) · Detail-pages table · Scope summary · closing block. **No "MVP" framing anywhere** — Goals describe what the code achieves now, Non-goals what it deliberately omits. The Scope-summary table replaces any older "MVP cut" matrix.
- **`01-domain-model.md`** — entities, IDs, relationships, lifecycles. Sections: ID scheme · Entities (one block each) · Relationships (ASCII) · Lifecycle/state machines (ASCII) · Required query patterns · closing block.
- **Per-component pages (`02-…`, `03-…`)** — pattern: **Responsibilities · Contract/API/Routes · Flow/Lifecycle · Implementation layout · closing block.**
- **`architecture-principles.md`** (global) — how the code is organised: layering, monorepo layout, dependency graph, language conventions, stack baseline. Long file (200–400 lines is normal).
- **`development-guidelines.md`** (global) — toolchain, code style, defensive coding, version control, testing pyramid, repo hygiene, definition of done, AI-agent rules. Long file. **Produced by the companion `development-guidelines` skill** — it detects the repo's languages, applies a coding style (Tiger Style or Clean Code), and assembles this page from per-language templates. Invoke that skill (via the Skill tool) rather than writing this page from scratch; it returns to this skill's Phase 4 for the final cross-link pass.
- **`design-guidelines.md`** (global) — adopted visual foundations, interaction conventions, adaptation, accessibility, motion, and design acceptance evidence. Produced by the companion `design-guidelines` skill; package-specific differences live in `NN-design.md` or an existing equivalent page.
- **`mobile-design-guidelines.md`** (global) — mobile layout and breakpoints, content priority, touch, navigation, calls to action, forms, performance, mobile accessibility, search visibility, and a `Mobile definition of done`. Produced by the companion `mobile-design-guidelines` skill; opens with a Read first link to `design-guidelines.md`, which governs on overlap. Package differences live in `NN-mobile-design.md` or an existing equivalent page.
- **Per-package spec that shadows a global one** — open with a **Read first** pointer to the global page, then describe only the per-package deltas. Don't restate the global rules.
- **`canonical-types.schema.json`** (sidecar) — JSON Schema Draft 2020-12, one `$def` per entity; per-package schemas `$ref` the global schema for shared types. The global schema holds only **truly shared** types (`Id`, `Timestamp`, `Url`, `Email`, `Bytes`, `Milliseconds`, `ErrorEnvelope`, `NonEmptyString`); a type goes global only when at least two apps reference it.

## Layered structure

Two layers — **global** and **per-package** — with strict rules. The per-package layer has a default location and an optional co-located one:

- **Global** (`.specs/`) — repo-wide, cross-cutting. Architecture principles, development guidelines, design and mobile design guidelines when applicable, shared types schema.
- **Per-package, default** (`.specs/<package>/specs/`) — package-specific. Numbered detail pages, package schema. `<package>` is the app/package/workspace name. This is the default home for per-package specs.
- **Per-package, co-located (optional)** (`<package-location>/.specs/`) — the same per-package specs may instead live inside the package directory (e.g. `apps/web/.specs/`, `packages/core/.specs/`). Use this when a package is self-contained and you want its specs to travel with it; otherwise prefer the default `.specs/<package>/specs/`.

A **single-project repo** uses only the global layer — specs in `.specs/`, plans in `.specs/plans/`. Plans follow the same scheme as specs: repo-wide in `.specs/plans/`, per-package in `.specs/<package>/plans/` (or a co-located `<package-location>/.specs/plans/`).

Rules:

1. **Per-package specs may reference global specs**; global specs do not reference per-package specs.
2. **No duplicated content.** If two per-package specs say the same thing about a cross-cutting concern, promote to global and have both reference it.
3. **Per-package specs that shadow a global topic open with a "Read first" pointer.** They state only the per-package deltas.
4. **App-specific limits live in per-package specs**, even though the *meta-rule* for declaring limits lives in the global development guidelines. Concrete values are app concerns; rules about declaring values are repo concerns.

## Change specs

A **canonical spec** describes what exists in the current branch. A **change spec** proposes a delta to it. The two are different document types with inverted rules, and this skill writes both.

- **Canonical spec** — numbered, layered directory of pages. Body describes what is. Lives in `.specs/` and `.specs/<package>/specs/` (or a co-located `<package-location>/.specs/`).
- **Change spec** — a single document proposing changes that do **not** yet exist. Body describes what will change, in future/imperative voice. Lives in `.specs/changes/`, named `YYYY-MM-DD-short_snake_case_title.md`.

A change spec references the canonical pages it touches by path and heading, restates each affected section as the prose it should become once merged, carries an inline JSON Schema fragment for any new or changed entities, and lists the implementation pointers an agent needs. The goal is that an agent can take the change spec plus its references and implement the change.

When the change ships in code, the change spec is **merged** into the canonical spec: each proposed block is applied to its canonical page, the schema fragment folds into the canonical schema, and the change spec moves to `.specs/changes/merged/` with its `Status` flipped to `Merged`. It is preserved as dated history, not deleted.

Change specs describe future implementation. Canonical guidelines may record adopted policy under the policy distinction above, but cannot claim that unshipped implementation or enforcement exists. Do not edit canonical implementation descriptions to claim a change has shipped before it has; that is what the change spec is for.

The change-spec lifecycle is `Proposed` → `Accepted` → `Implemented` → `Merged`. Full template, document structure, and merge procedure are in [`references/change-specs.md`](references/change-specs.md). Read it before writing or merging a change spec.

## Voice and decisions

Spec voice is declarative present tense describing what exists; past tense in Decisions; question form in Open questions; no marketing voice, no emoji, no exclamation points; short declarative sentences. Every non-obvious choice is recorded in the closing block as a `Decision` (`*label.* **choice.** concrete why`) — a spec without a Decisions list hasn't done enough thinking. The full voice rules and worked Decision examples are in [`references/voice-and-decisions.md`](references/voice-and-decisions.md); read it when phrasing feels awkward.

## What NOT to do

- **Don't use MVP framing.** No "Goals (MVP)", "Non-goals (MVP)", "MVP cut summary", "at MVP", "deferred". The spec describes what the code does now.
- **Don't speculate about future work** in a canonical spec's body. Future work belongs in Open questions, or in a **change spec** (see [§Change specs](#change-specs)) — a separate single document under `.specs/changes/` whose whole job is to propose a delta.
- **Don't restate global content in per-package specs.** Use a "Read first" pointer.
- **Don't add fields to schemas that aren't in the code.** A schema field with `description: "Reserved for next iteration"` is a lie. If the field doesn't exist, leave it out and put the gap in Open questions.
- **Don't write tutorials inside specs.** Specs define structure; tutorials and runbooks are separate doc types.
- **Don't wrap the spec in code comments or quote blocks.** Markdown headings are the structural API; respect them.
- **Don't number global specs.** They're standalone references, not a numbered series.
- **Don't omit the closing Assumptions / Decisions / Open questions block.** Even `(None at this stage.)` is a valid Open Questions entry.

## Reference files

- [`references/section-templates.md`](references/section-templates.md) — Detailed section skeletons for overview, domain-model, architecture, dev-guidelines, canonical-types schema. Read when you need a starting point for a specific page type.
- [`references/voice-and-decisions.md`](references/voice-and-decisions.md) — Worked examples of the Decisions pattern and the voice rules. Read when phrasing feels awkward.
- [`references/checklist.md`](references/checklist.md) — Pre-handoff checklist (no MVP language, all cross-refs resolve, closing block on every page, schema sidecar matches body claims). Read after writing, before declaring done.
- [`references/change-specs.md`](references/change-specs.md) — Change-spec document type: how a proposed-change document differs from a canonical spec, its single-document structure, the `Proposed → Accepted → Implemented → Merged` lifecycle, and the merge procedure. Read when the user wants to propose a change to an existing spec or merge a shipped change back in.
- [`references/examples.md`](references/examples.md) — Two worked runs: promoting a per-package page to global, and adding a sibling app modelled on existing specs. Read when a request matches one of these shapes.
- [`references/model-policy.md`](references/model-policy.md) — Why the plugin's five roles run on the session model (they are inline, nothing to pin), which are reasoning-heavy enough to want a capable model, and how to run spec-reviewer as an enforced `Workflow` sub-agent. Read if unsure what the session should run on.
