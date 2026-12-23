# Pre-handoff checklist

Run through this list before declaring a spec done. The checklist enforces the **describes-what-exists** rule and the structural conventions; mistakes here are easy to introduce and hard to spot once the doc is shipped.

---

## Branch reality

- [ ] Every body section describes code, configuration, or contracts that exist in the current branch. Adopted guidelines are current policy contracts; implementation and enforcement claims still require branch evidence.
- [ ] No body section uses "MVP", "deferred", "for now", "at MVP", "for the moment", or "in the next iteration".
- [ ] Aspirational content lives **only** in the closing `Assumptions / Decisions / Open questions` block.
- [ ] If the spec describes a thing the code doesn't have, the gap is captured as an Open question and flagged to the user.

---

## Design guidelines (when applicable)

- [ ] Visual surfaces have applicable design guidelines or a recorded reason they are not needed; backend-only scope does not trigger visual policy creation.
- [ ] First-use discovery distinguishes greenfield from existing design, confirms unresolved material decisions, and reuses answers already given.
- [ ] Observations, adopted policy, implementation claims, and existing enforcement are distinguished; known gaps remain explicit.
- [ ] Token authorities and relevant evidence are linked without creating duplicate inventories or overwriting existing DESIGN.md files.
- [ ] Design acceptance names applicable surfaces/states and evidence types; missing rendered or interaction evidence is not reported as passing.
- [ ] Package design pages inherit shared rules and document only scoped differences.
- [ ] Accessibility target and scope are confirmed or explicitly unsettled; standard criteria and stronger project policies are distinguished.
- [ ] Accessibility acceptance names applicable journeys and evidence; verified, failed, not tested, and reasoned not-applicable results do not imply wider conformance. Known barriers remain explicit, including approved deferrals.

## Mobile design guidelines (when applicable)

- [ ] Web surfaces used on phones or tablets have mobile design guidelines. Web surfaces confirmed as desktop-only, and native apps, have a recorded Decision explaining why not; backend-only scope needs none.
- [ ] The mobile page opens with a Read first link to design-guidelines when it exists and does not restate or silently override its decisions.
- [ ] Baseline rules were tailored, not pasted: settled project values (breakpoints, text size, target size, budgets) win, departures are Decisions, and inapplicable sections are omitted or marked not applicable with a reason.
- [ ] Stronger project policies (such as 44 × 44 CSS px targets) are not presented as WCAG minima.
- [ ] `Mobile definition of done` names surfaces, widths, devices or emulators, and network profiles; emulation is not reported as a real-device result, and missing evidence is not reported as passing.

## File structure

- [ ] Per-package spec files are numbered `NN-name.md` (two-digit prefix, kebab-case suffix).
- [ ] Global spec files (in `.specs/`) are **not** numbered.
- [ ] An overview (`00-overview.md`) exists for any spec set with two or more files.
- [ ] A `canonical-types.schema.json` sidecar exists if the spec describes typed entities.

## Headers

- [ ] Every markdown spec file opens with `**Status:** … · **Date:** YYYY-MM-DD · **Owner:** …`.
- [ ] Status is `Draft`, `Implemented`, or `Deprecated` — no other values.
- [ ] Date reflects today's date (or the meaningful revision date) in `YYYY-MM-DD`.
- [ ] Global specs and any per-package spec that shares a name with a global one have a `· **Scope:** …` qualifier.

## Closing block

- [ ] Every markdown spec file ends with a `## Assumptions and open questions` section.
- [ ] The section has three subheadings: `**Assumptions**`, `**Decisions**`, `**Open questions**`.
- [ ] No subheading is omitted; if there are no items, write `(None at this stage.)`.
- [ ] Decisions follow the format `*<label>.* **<choice>.** <rationale>.` — italic label, bold choice, prose why.
- [ ] No Decision uses superlatives ("best", "easiest", "most powerful") in place of rationale.

---

## Layered structure

- [ ] If the per-package spec set covers a topic also covered by a global spec, the per-package file opens with a **Read first** pointer and only documents per-package deltas.
- [ ] No per-package spec restates a global rule. Global rules are referenced, not duplicated.
- [ ] No global spec references a per-package file (the dependency runs one way).
- [ ] App-specific limit values live in per-package dev guidelines; the meta-rule lives in the global one.

---

## Schema sidecar

- [ ] `canonical-types.schema.json` uses `$schema: https://json-schema.org/draft/2020-12/schema`.
- [ ] Per-package schemas `$ref` the global schema for shared types (`Id`, `Timestamp`, `Url`, etc.) rather than redefining them.
- [ ] Every entity referenced in the spec body has a definition in the schema.
- [ ] Schema fields match what the code actually persists / sends — no "reserved for next iteration" fields that don't exist.

---

## Cross-links

- [ ] Every internal link `(some-spec.md)` resolves to a real file in the same directory.
- [ ] Every cross-directory link uses a relative path that resolves (`../specs/foo.md` from a per-package spec).
- [ ] **`.specs/README.md` lists every new file you wrote.** Walk the diff: for each new path under `.specs/`, confirm the index references it. Adding a new file without indexing it is the most common miss; check it twice. If the index didn't exist, you created it.
- [ ] If this spec set is per-package, `.specs/<package>/README.md` exists and opens with a pointer at the global specs at `.specs/`, then lists the per-package set.
- [ ] If this work **promoted** content from per-package to a new global spec, both:
  - The new `.specs/<name>.md` is listed in `.specs/README.md`'s global section, AND
  - The per-package file's "Read first" pointer goes to the new global spec.
- [ ] Deferred items (Open questions, planned-but-absent Decisions) were collected, and the user was **asked** whether to draft change specs for them. Change specs were created only if the user said yes.

---

## Voice

- [ ] No emoji.
- [ ] No exclamation points.
- [ ] No "easily", "simply", "just", "powerful", "robust", "scalable", "seamlessly".
- [ ] Body uses present tense for what exists.
- [ ] Decisions use past tense or "we chose" framing.
- [ ] Open questions use question form.

---

## Length and rhythm

- [ ] Each spec file is roughly 100–300 lines (architecture-principles, development-guidelines, design-guidelines, and mobile-design-guidelines may exceed this).
- [ ] No paragraph longer than ~4 sentences (split or convert to a list).
- [ ] Tables for any list with parallel structure (routes, fields, tokens).
- [ ] ASCII diagrams for shapes (system, state machines, dependency graphs).

---

## Change specs

Apply this section instead of "Branch reality" when the document is a **change spec** (a single file under `.specs/changes/`). See [`change-specs.md`](change-specs.md).

- [ ] File is a single markdown document at `.specs/changes/YYYY-MM-DD-short_snake_case_title.md` (ISO date prefix, snake_case title).
- [ ] Header is `**Status:** … · **Date:** … · **Owner:** … · **Target:** …`; Status is one of `Proposed`, `Accepted`, `Implemented`, `Merged`.
- [ ] An `Affected spec pages` table lists every canonical page the change touches, each linked with a path that resolves from `.specs/changes/`.
- [ ] Each `Proposed changes` block names the exact canonical section it changes, is marked Add / Modify / Remove, and is written in canonical voice (the prose it will become on merge).
- [ ] New or changed entities appear as an inline JSON Schema `$defs` fragment under `Type changes`, using Draft 2020-12 and `$ref`-ing the global shared types.
- [ ] A `Merge plan` spells out the mechanical steps to fold the change into the canonical spec.
- [ ] The closing `Assumptions / Decisions / Open questions` block is present; undecided design lives in Open questions, not as hedged body prose.
- [ ] `.specs/README.md` lists the change spec under a Change specs section.
- [ ] On **merge**: every `Proposed changes` block has landed on its canonical page, the schema fragment is folded in, the file has moved to `.specs/changes/merged/`, `Status` is `Merged` with a `**Merged:**` date, and `.specs/README.md` no longer lists it as pending.

---

## When the checklist finds a problem

For each unchecked item:

1. If it's a **typo or missing pointer** — fix in place, re-check.
2. If it's a **structural gap** (missing closing block, missing schema entity) — fix in place.
3. If it's a **branch-reality violation** ("the spec describes thing X that doesn't exist") — flag to the user and either remove from the body (move to Open questions) or open a separate plan to bring the code in line.
4. If it's a **voice violation** in many places — pass through the file once with the voice rules in mind; rewrite, don't patch.

Run the checklist again after fixes. Fresh eyes catch things mid-fix eyes miss.
