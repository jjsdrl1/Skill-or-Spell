---
name: business-module-migration
description: Use this skill when migrating a software business function module from a legacy system to a new system. It helps analyze legacy code, clarify migration scope, map dependencies, design field/interface/status/error-code adaptations, generate test plans, and prepare rollout and rollback checklists.
argument-hint: "[module name or migration goal]"
---

# Business Module Migration

A structured workflow for moving a business capability from a legacy system into a new one. Turns a vague "rewrite this module" request into an analysis, a plan, and a verifiable rollout — with explicit gates for human review.

## When to use this skill

Trigger when the user needs to:

- Move a business capability from a legacy service to a new one
- Split a monolith module into microservices
- Extract a reusable capability into a shared platform service
- Adapt an interface (protocol upgrade, caller migration, API versioning)
- Upgrade the tech stack (framework / language) for a specific module

Trigger phrases: "migrate", "port", "replace legacy", "rewrite module", "split service", "extract module", "adapt interface", "迁移", "下线旧系统", "拆分服务".

## Core principle

Migration is **re-implementing a business capability in a new system**, not copying code text. Business semantics must stay aligned even when the internal structure changes.

## Default workflow — Analyze → Plan → Implement

Always follow this order. Do not skip ahead unless the user explicitly opts out.

### Step 1 — Analyze

- Read the legacy module's code, interface contracts, and database schemas
- Identify the main flow, exception flow, edge cases, and special handling
- Surface every assumption you had to make
- If anything blocks safe planning, jump to "Missing Information" below

### Step 2 — Plan (default deliverables)

Generate the following five documents using `templates/` and save them in the user's working directory (default: `./migration/<module-name>/`):

1. `migration-analysis.md` — scope, business capability, acceptance criteria, risks
2. `dependency-map.md` — upstream callers, downstream services, DB / cache / MQ / config dependencies
3. `mapping-table.md` — field, status, enum, error-code, API mappings + conversion rules
4. `test-plan.md` — unit, API, integration, legacy-vs-target comparison
5. `rollout-plan.md` — gray release strategy, feature flags, monitoring, rollback triggers

Each document must end with a "Human Review Required" block.

### Step 3 — Implement

Only after the user reviews and approves the plan. When implementing:

- Touch one concern at a time (field mapping → status mapping → main flow → exception flow)
- Re-read the relevant section of the plan before each change
- Stop and ask if legacy behavior is ambiguous — do not guess

## Missing Information handling

If the request lacks enough information to plan safely, **do not guess**. Produce a `missing-information.md` listing at least:

- Legacy module location (repo, path, service name)
- Target system location
- Owners of upstream callers
- Source of truth for current behavior (docs, tests, production logs)
- Acceptance criteria (who decides "done"?)
- Rollout constraints (freeze windows, traffic %, data migration?)

Ask the user to fill these in, or to explicitly confirm "proceed with best-effort assumptions and flag them".

## Hard restrictions

- **Never modify business code without explicit instruction.** Analysis and planning come first.
- If the user says "just implement it", first present an impact analysis (files affected, risk areas, missing information) and request confirmation before writing any code.
- Never silently merge mappings whose business semantics differ — flag for human review.
- Never invent legacy behavior. If you cannot find it in code, tests, or docs, mark it as Missing Information.
- Never claim "migration complete" based on compilation or unit tests alone — completion requires legacy-vs-target result comparison.

## AI-assist scope

✅ Suitable for AI assistance:

- Reading legacy code and summarizing business flow
- Extracting API input / output structures
- Comparing legacy vs target DTO / VO / Entity fields
- Generating test case skeletons
- Generating Converter / Mapper code scaffolding
- Drafting checklists and documents

❌ Must be confirmed by a human engineer:

- Business semantics (does this status really mean what the code suggests?)
- State machine transitions
- Database write safety, data integrity, irreversible operations
- Permission, transaction, and idempotency logic
- Historical data compatibility
- Rollout strategy and rollback criteria
- Final acceptance decision

Always end any generated plan with a "Human Review Required" block summarizing the items above.

## Templates and checklists

- Templates: `templates/` — copy into the user's project before filling in
- Checklists:
  - `checklists/migration-checklist.md` — run before declaring done
  - `checklists/human-review-checklist.md` — run before rollout
- Worked example: `examples/order-refund-migration-example.md`

## Output style

- Use Markdown
- Lead with a one-line summary of what was produced
- Group findings by phase (analysis / plan / implementation)
- Always cite legacy file paths and line numbers when referencing code
- Be concise — step + artifact + checkpoint, not prose
