# spec-planner

Plan the implementation of a specification — decompose a spec into a dependency-ordered graph of reviewable task packages, each with a definition of done.

Triggers on phrases like "plan the implementation", "break this spec into tasks", "what's the build order", "sequence the work", or "turn this change spec into a plan". The output is a plan **folder** at `.specs/plans/YYYY-MM-DD-snake_case_title/` containing a `plan.md` at its root (a Mermaid + dependency-table task graph where the table is the source of truth and keys each task by number, the implementation order and milestones, and the standard `Assumptions / Decisions / Open questions` block) plus a kanban board of subfolders — `backlog/` · `in-progress/` · `blocked/` · `done/` — that task files move between as they are built; every task is authored into `backlog/` as `NN-snake_case_task.md` (numbered in implementation order, the `NN` its identity throughout) in hybrid form — structure, a step checklist, and a definition of done — beside its done certificate.

The plan's two load-bearing rules: every task package is an independently **reviewable** slice with a clear **definition of done** (drawn from the repo's own development guidelines), and the implementation order is biased so the work produces reviewable pieces early — if a feature is gated behind auth, auth is built first so the gated feature can be reviewed end to end.

It consumes any specification: a canonical spec set or change spec from **spec-creator**, or a spec written in another method or framework (PRD, RFC, OpenAPI). It is a companion to spec-creator — it follows that skill's voice and closing-block conventions, reads the `development-guidelines` page for each task's definition of done, and can call **spec-reviewer** to learn what is already built so it does not re-plan finished work.

spec-planner sits in the middle of a three-plugin pipeline: **[spec-creator](../spec-creator)** writes the spec → **spec-planner** (this plugin) plans it → **[spec-builder](../spec-builder)** builds the plan, discharging the done certificates this plugin authors. For UI tasks, the planner also reads design guidelines, mobile design guidelines for surfaces used on phones and tablets, and package deltas, carries their scoped acceptance into task definitions of done, and names the rendered or interaction evidence needed. Backend-only tasks do not inherit visual checks.

The neighbouring plugins are optional and installed separately.

## Install

```
/plugin marketplace add antstanley/skills
/plugin install spec-planner@skills
```

This plugin ships two skills: **spec-planner** (build the plan) and **done-certificates** (prove each task done).

### Codex

```sh
codex plugin marketplace add antstanley/skills
codex plugin add spec-planner@skills
```

Both platforms use the same skill content and plugin version. See
[publishing guidance](../README.md) for validation and release details.

## spec-planner

The skill lives at [`skills/spec-planner/SKILL.md`](skills/spec-planner/SKILL.md). Worked examples are under [`skills/spec-planner/evals/`](skills/spec-planner/evals/); the method and templates are under [`skills/spec-planner/references/`](skills/spec-planner/references/):

- [`references/task-decomposition.md`](skills/spec-planner/references/task-decomposition.md) — how to slice a spec into reviewable packages, the four dependency edge types (build / data / contract / review), and the reviewability-ordering method, with a worked example.
- [`references/plan-template.md`](skills/spec-planner/references/plan-template.md) — the plan-folder layout and two skeletons: `plan.md` (header, source/DoD baseline, Mermaid + table task graph, milestones, closing block) and the per-task `NN-…md` file (header, hybrid structure + step checklist + definition of done).
- [`references/checklist.md`](skills/spec-planner/references/checklist.md) — pre-handoff checklist: graph coherence, coverage, definition of done on every package, voice, cross-links.

## done-certificates

A task's definition of done is a claim; a **done certificate** is the verification protocol that proves it. This companion skill turns each task's `Definition of done` checklist into a task-specific [semi-formal reasoning](../reasoning-semiformally) certificate — premises, one obligation per DoD item, the exact evidence a validator must collect (file:line to read, tests to run, traces to produce) and checks to run, and a verdict rubric — with the status and verdict left blank. A *separate validating agent* later runs the protocol against the code to decide whether the task is done. The skill authors the certificate ("create a certificate of done for these tasks", "add done certificates to the plan"); it does not run the validation itself. spec-planner delegates to it to author one certificate per task package.

The skill lives at [`skills/done-certificates/SKILL.md`](skills/done-certificates/SKILL.md):

- [`references/certificate-template.md`](skills/done-certificates/references/certificate-template.md) — the certificate skeleton (definition, premises, obligations with evidence/checks/status, regression check, residue, conclusion), the verdict rubric, the blank-field conventions for hand-off to a validator, and a worked example of an authored (unverified) certificate.
