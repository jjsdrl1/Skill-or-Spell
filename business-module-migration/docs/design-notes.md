# Design Notes

The reasoning behind the shape of this skill. Read this if you plan to extend or modify it.

## 1. Why the skill does not directly modify business code

Migration touches the most sensitive layer of a system: business logic, persistence, and money-affecting state. Three failure modes are common when AI writes code without an approved plan:

1. **Silent semantic drift.** The new code compiles and tests pass, but a state value subtly changes meaning. Discovered only after data corruption.
2. **Missed dependencies.** AI cannot see implicit consumers (cron jobs, Kafka topics, reporting jobs, downstream caches). Code change ships; downstream breaks.
3. **Untested rollback path.** Migrations get rolled back. If the rollback is not designed before the cut-over, recovery is improvised under pressure.

By gating implementation behind an analysis + plan, the skill forces these failure modes into the light early.

## 2. Why "analyze → plan → implement" is the default

Most migration incidents trace back to skipping one of these:

- Skipping **analyze** → wrong assumptions about legacy behavior
- Skipping **plan** → no agreement on scope or acceptance
- Letting **implement** happen alongside analysis → rework when assumptions are corrected

The default order is enforced in `SKILL.md`. The user can opt out, but doing so is an explicit decision, not a default.

## 3. Why the six-phase flow

The phases (goal → understanding → boundary → mapping → implementation → rollout) correspond to the natural causal order of a migration:

| Phase | Question it answers |
| ----- | ------------------- |
| Goal Confirmation | What are we migrating, and when is it done? |
| Legacy Understanding | What does the existing system actually do? |
| Boundary Mapping | Who else does this touch? |
| Mapping Design | How do legacy concepts translate? |
| Implementation | How do we build the new behavior? |
| Rollout | How do we ship safely and recover if we can't? |

Each phase has a **distinct artifact** so progress is visible and reviewable. Phases are sequential by default but allow overlap (e.g., dependency mapping can start during legacy understanding).

## 4. Why templates and checklists are separate

**Templates** are *generators*: they describe what a document should contain. They are filled in once per migration.

**Checklists** are *gates*: they are run repeatedly throughout the migration to verify nothing was skipped. They are not artifacts you fill in once and forget.

Mixing the two leads to bloated templates and stale checklists. Keeping them separate makes both reusable.

## 5. Why "human review" gets its own checklist

The general migration checklist mixes mechanical items ("are tests written?") with judgment items ("does this state transition preserve business semantics?"). Mechanical items can be confidently AI-driven; judgment items cannot.

Splitting `human-review-checklist.md` out:

- Makes the human accountability surface explicit
- Lets teams treat it as an audit log
- Prevents the AI from accidentally "completing" a judgment item

This split also matches how real teams operate: the IC runs the migration checklist; tech lead / SRE / on-call signs the human-review checklist before traffic cut-over.

## 6. Why the skill is structured as Markdown-only

- No build step, no install dependency, no version drift
- Templates can be copy-pasted into any repo and rendered by any markdown viewer
- The skill is reviewable as plain text — auditors and engineers can read it end-to-end
- Markdown is the lingua franca for both Claude Code and human review

We deliberately avoided shipping scripts, Python tools, or generators. The skill's value is in the **methodology and the prompts it gives Claude**, not in code.

## 7. How to extend this skill

Good directions:

- **Domain-specific templates.** Payments, search, identity, billing — each has recurring concerns worth pre-codifying as a `templates/payments-migration-template.md`.
- **More worked examples.** One example per migration archetype (monolith split, protocol upgrade, language migration) builds a strong pattern library.
- **Linkage to test harnesses.** A `harness/` directory could hold reusable legacy-vs-target comparison drivers (without becoming a full tool).
- **Integration with the team's runbook.** If your team has a standard rollback runbook, link to it from `rollout-plan-template.md` and check it from `human-review-checklist.md`.

Avoid:

- Adding code generators that produce business logic — that re-introduces the failure modes Section 1 was designed to prevent.
- Embedding company-specific business rules into the skill — those belong in your project's `CLAUDE.md`, not here.
- Inflating SKILL.md with prose. The skill spec is a directive, not an essay; long SKILL.md files dilute the directives Claude follows.

## 8. Open questions worth re-examining

- **Granularity of the dependency map.** Today we ask for a flat list. For very large modules, a graph format (Mermaid?) might be worth a future template.
- **Comparison harness ownership.** The skill outlines the harness but does not ship one. Teams may want a reusable comparator they can drop in.
- **Multi-module migrations.** The skill assumes one module at a time. For a multi-module campaign, a higher-level "program plan" template may be useful.
