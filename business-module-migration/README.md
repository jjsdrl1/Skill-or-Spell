# business-module-migration

A Claude Code Skill for **migrating software business function modules** from a legacy system to a new system in a structured, auditable way.

> 一个 Claude Code Skill，用于在迁移软件业务功能模块时，系统化完成「目标确认 → 业务理解 → 依赖梳理 → 映射设计 → 实现验证 → 灰度上线」全过程。

## What this skill does

It turns a vague migration request into a sequenced plan with five concrete deliverables:

1. `migration-analysis.md` — scope, business capability, acceptance criteria, risks
2. `dependency-map.md` — upstream / downstream services, DB, cache, MQ, configs
3. `mapping-table.md` — field, status, enum, error code, API mappings
4. `test-plan.md` — unit / API / integration tests + legacy-vs-target comparison
5. `rollout-plan.md` — gray release, feature flags, monitoring, rollback

Each document is generated from a template in `templates/` and validated against the checklists in `checklists/`.

## Suitable scenarios

| Scenario | Example |
| -------- | ------- |
| Legacy → new system | Sunsetting a monolith; rewriting a service |
| Monolith → microservices | Splitting a service along a bounded context |
| Capability extraction | Lifting a shared capability into a platform service |
| Interface adaptation | Protocol upgrade (REST → gRPC), API versioning |
| Tech stack upgrade | Framework or language migration for a module |

## What it solves

- Prevents "code copy" disguised as migration — forces a re-implementation mindset
- Surfaces hidden dependencies before they cause incidents
- Makes business-semantics alignment explicit (not just field-name alignment)
- Standardizes rollout / rollback so on-call doesn't carry the risk
- Accumulates reusable templates and checklists across migrations

## What it does NOT replace

- Engineering judgment on business semantics
- Data safety, permission, transaction, and idempotency review
- Final acceptance and rollout decisions
- Production debugging during gray release

This skill is **AI-assisted, engineer-owned**. Treat all AI-generated content as a draft.

> 业务语义、数据安全、权限、事务、幂等、上线回滚必须由工程师确认。AI 仅辅助提效。

## Directory structure

```
business-module-migration/
├── README.md
├── SKILL.md
├── docs/
│   ├── methodology.md         # Full six-phase migration methodology
│   ├── usage-guide.md         # How to drive the skill in a real project
│   └── design-notes.md        # Why the skill is shaped this way
├── templates/
│   ├── migration-analysis-template.md
│   ├── dependency-map-template.md
│   ├── mapping-table-template.md
│   ├── test-plan-template.md
│   └── rollout-plan-template.md
├── checklists/
│   ├── migration-checklist.md
│   └── human-review-checklist.md
└── examples/
    └── order-refund-migration-example.md
```

## Installation

### As a personal Claude Code skill

Copy this directory to:

```
~/.claude/skills/business-module-migration
```

### As a project-level skill

Copy this directory into your project root:

```
<project-root>/.claude/skills/business-module-migration
```

After copying, restart Claude Code (or reload skills) so it discovers `SKILL.md`.

## Usage examples

```text
/business-module-migration "Migrate refund module from legacy-order-service to order-service-v2"
```

```text
/business-module-migration "Analyze migration risks for user permission module under src/main/java/..."
```

```text
/business-module-migration "Plan the rollout for the inventory-deduction migration; we cannot lose any writes"
```

You can also invoke it in natural language — anytime your prompt mentions migrating, porting, or rewriting a module, Claude will load this skill.

## Recommended workflow

1. **State the goal** — give the skill the module, the legacy location, and the target system
2. **Let the skill ask** — if Missing Information is reported, fill it in before continuing
3. **Review the plan** — read all five generated documents; treat them as drafts
4. **Run the human-review checklist** — `checklists/human-review-checklist.md`
5. **Implement in slices** — main flow first, then exception flow, then edge cases
6. **Verify** — legacy-vs-target comparison must pass before rollout
7. **Roll out gray** — follow `rollout-plan.md`; keep the rollback button warm
8. **Retrospect** — fold lessons back into the templates

## Output documents

| File | Phase | Purpose |
| ---- | ----- | ------- |
| `migration-analysis.md` | Goal + Understanding | Scope, business capability, acceptance |
| `dependency-map.md` | Boundary | All inbound / outbound dependencies |
| `mapping-table.md` | Mapping | Field / status / enum / error / API translations |
| `test-plan.md` | Verification | Coverage strategy and comparison plan |
| `rollout-plan.md` | Rollout | Gray release, monitoring, rollback |

## Human confirmation boundary

The skill marks items for human review whenever they touch:

- Business semantics (especially state transitions)
- Data integrity / irreversible writes
- Permission and authorization logic
- Transaction boundaries
- Idempotency logic
- Historical data compatibility
- Rollout risk and rollback criteria
- Final acceptance

## License

Choose the license that fits your team. This skill ships with no implicit license — pick one before sharing externally.
