# Usage Guide

How to drive `business-module-migration` inside a real project.

## 1. First-time setup

Install the skill once (see `README.md`). Confirm Claude Code lists it:

```
/skills
```

You should see `business-module-migration` in the list.

## 2. Describing the migration task

The skill performs best with a structured first prompt. A good prompt names:

- **What** — the module / capability
- **From** — legacy location (service + repo path)
- **To** — target location (service + repo path)
- **Why** — business motivation
- **Constraints** — deadlines, freeze windows, data migration, traffic %

Example:

```
/business-module-migration "Migrate the Order Refund module
 from legacy-order-service (src/main/java/com/.../refund/**)
 to order-service-v2 (modules/refund/**).
 Driver: sunset legacy by end of Q3.
 Constraint: cannot lose any refund records; must support 7-day parallel run."
```

A weak prompt like "migrate the refund module" will still work — the skill will reply with a Missing Information list and ask before planning.

## 3. Letting the skill analyze legacy code

Once the skill has the locations, ask:

```
Read the legacy module under <path>. Summarize the main flow,
exception flow, and any non-obvious special handling.
Cite file:line for everything you find.
```

The skill will:

- Read the legacy code
- Produce a business-flow summary
- List assumptions it had to make
- Flag anything that needs human confirmation

You should **read the summary against the source** before trusting it. Treat it as a draft.

## 4. Generating the migration analysis document

After the legacy is understood, ask:

```
Generate migration-analysis.md using templates/migration-analysis-template.md.
Fill what you know; leave the rest as TODO with a question.
```

The skill will produce a draft of:

- Scope (in / out)
- Core business capability
- Main and exception flows
- Acceptance criteria
- Risks

Review every TODO. Fill in what only humans know (deadlines, owners, business decisions).

## 5. Generating the dependency map

```
Generate dependency-map.md. Walk the legacy code for:
inbound callers, outbound services, DB tables (with read/write),
cache keys, MQ topics, configs, third-party APIs.
For each, propose how it maps in the target system.
```

The skill will produce a structured map. Watch especially for:

- Cron jobs and async workers (often missed)
- Shared DB tables also written by other modules
- Implicit dependencies through cache or MQ

## 6. Generating the mapping table

```
Generate mapping-table.md by diffing the legacy DTO/VO/Entity
against the target equivalents. Cover fields, statuses, enums,
error codes, and API paths.
```

The skill will produce a table with:

- Legacy → target field mapping
- Type changes and conversion rules
- Status / enum semantic alignment
- Error-code mapping
- Items marked "Human Confirmation Required"

Always confirm state-machine alignment yourself — AI cannot reliably infer state semantics.

## 7. Generating the test plan

```
Generate test-plan.md. Cover unit, API, integration, and
legacy-vs-target comparison. Include database result verification.
```

The skill will draft:

- Coverage strategy per layer
- Main-flow test cases
- Exception and boundary cases
- Comparison harness outline (same input → diff outputs / DB rows / logs)

Add domain-specific cases the AI cannot know.

## 8. Generating the rollout & rollback plan

```
Generate rollout-plan.md. Use a percentage gray release.
Cover feature flags, monitoring metrics, alerts, rollback
triggers, and the exact rollback steps.
```

The skill will draft a plan you must adapt to your infra. Rollback steps must be **verified in a staging drill**, not just written down.

## 9. Implementing the migration

After the plan is reviewed, you can ask the skill to implement specific slices:

```
Implement the field mapping (legacy RefundEntity → target Refund).
Stick to the conversion rules in mapping-table.md.
Do not touch business logic outside the mapper.
```

Keep slices small. The skill is told to **stop and ask** when legacy behavior is ambiguous — let it.

## 10. Retrospective

After full cut-over:

```
Generate a retrospective: what went well, what we missed,
what to update in templates/ and checklists/.
```

Fold concrete patches back into the skill so the next migration is cheaper.

## Notes and caveats

- **Treat AI summaries as drafts.** Read the source code yourself for any decision that affects data or money.
- **Do not let the skill modify production code without an approved plan.** The hard restrictions in `SKILL.md` exist for a reason.
- **Save intermediate documents in your repo** (e.g., `docs/migration/<module>/`). They are review artifacts, not throwaways.
- **Re-run the checklists at every phase boundary**, not just at the end.
- **Re-prompt with new context** if you learn something the skill should know — it does not auto-rediscover.
- **Human review is required** before any irreversible action: DB writes, dual-write enablement, traffic cut-over, rollback.
