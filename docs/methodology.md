# Software Business Module Migration Methodology

## 1. Positioning

### Problem this methodology addresses

During system evolution, teams frequently need to migrate existing business capabilities from a legacy system to a new one. Migration is not a code copy — it is a **re-landing of business capabilities in a new context**. Sloppy migrations introduce business-logic drift, data inconsistency, and incidents.

### Applicable scenarios

| Scenario | Typical example |
| -------- | --------------- |
| Legacy → new system | Sunsetting a monolith, replacing a legacy platform |
| Monolith → microservices | Module decomposition, redrawing service boundaries |
| Capability reuse | Lifting a shared capability into a platform service |
| Interface adaptation | Protocol upgrade, caller migration |
| Tech-stack upgrade | Framework or language migration |

### Core goals

- **Behavioral consistency** — given the same input, the new and legacy systems produce semantically equivalent business results.
- **Process control** — every phase has explicit artifacts; progress is trackable; problems are locatable.
- **Safe rollout** — gray release and rollback are in place; production risk is contained.
- **Knowledge accrual** — methods, templates, and checklists are reusable for the next migration.

> This methodology is **engineer-led**. The AI assistant accelerates analysis, generation, and inspection — it does not replace engineering judgment.

## 2. Core principles

**① Understand the business before moving the code.** Migration is a transfer of business capability, not text. Read what the legacy does and *why* before deciding how to re-implement.

**② Define the boundary before slicing the work.** Unclear scope causes endless rework. Decide what is in scope, what is out, what each system owns, and how callers cut over — before any task breakdown.

**③ Align contracts before internal implementation.** Inputs and outputs are the new system's contract. Internal structure can differ; the contract cannot.

**④ Business semantics trump code structure.** The new system need not mirror the legacy code, but state meanings, field definitions, and enum semantics must match. Otherwise the code runs and the business breaks.

**⑤ Get the main flow working before exception branches.** Prove the happy path end-to-end first. Then cover error handling, edge cases, and degradation.

**⑥ "Done" is verified results, not committed code.** Completion requires interface tests, log comparison, and database result comparison between legacy and target.

**⑦ Keep compatibility and rollback paths.** Rollout is incremental. Support parallel running, percentage cut-over, and a one-click rollback that takes minutes, not hours.

**⑧ Sink experience into templates and standards.** Field maps, interface diffs, and test sets from each migration become reusable assets.

## 3. Six-phase migration flow

### Phase 1 — Migration Goal Confirmation

**Goal:** establish scope, motivation, and completion criteria; align stakeholders.

**Actions:**

- Confirm which modules are in scope (and which are out)
- State the business driver (sunset, decoupling, etc.)
- Define what "done" looks like (DoD)
- Confirm timeline and milestones

**Artifacts:**

- Migration scope document
- Definition of Done (DoD)

**AI can assist with:**

- Drafting the goal document from existing tickets or docs
- Generating the migration checklist skeleton

### Phase 2 — Legacy System Understanding

**Goal:** read what the legacy does and how. Surface the core logic and flow.

**Actions:**

- Read legacy code, interface contracts, and database schemas
- Map the core main flow (happy path)
- Identify exception flows and edge cases (errors, degradation, idempotency)
- Read operational logs, historical bugs, and comments to understand *why* special handling exists
- Confirm key logic with the legacy owners or product

**Artifacts:**

- Legacy business flow description (text or diagram)
- Core interface inventory (with input / output schemas)
- Key business rule notes

**AI can assist with:**

- Reading legacy code and summarizing the business flow
- Extracting interface input / output and drafting interface docs
- Summarizing database field meanings

> ⚠️ Business-semantics correctness **must be confirmed by the engineer**. AI summaries are drafts.

### Phase 3 — Boundary and Dependency Mapping

**Goal:** identify upstream and downstream dependencies. Ensure nothing gets dropped.

**Actions:**

- Identify upstream callers (who calls, in which scenarios)
- Identify downstream dependencies (services, DBs, caches, queues, third parties)
- Identify configuration dependencies (env, feature flags, dynamic params)
- Assess how each dependency maps in the new system (reuse / adapt / replace)

**Artifacts:**

- Dependency graph or table
- Caller impact analysis (who must change or be compatibility-wrapped)

**AI can assist with:**

- Extracting dependency call chains from code
- Comparing legacy vs target dependencies and producing a diff table

### Phase 4 — Mapping and Adaptation Design

**Goal:** design the data and interface mappings between legacy and target.

**Actions:**

- Field mapping (legacy → target field, with type and conversion rule)
- Status / enum mapping (semantic alignment, not just value matching)
- Error-code mapping (legacy → unified target codes)
- Interface protocol adaptation (REST ↔ gRPC, JSON shape, version compatibility)
- Compatibility strategy (parallel running, dual-write, read-only compat layer)

**Artifacts:**

- Field mapping table
- Status / enum mapping table
- Interface adaptation design

**AI can assist with:**

- Comparing legacy and target DTO / VO / Entity, producing a diff table
- Drafting field mappings from the diff
- Flagging type incompatibilities and missing fields

> ⚠️ State-transition semantics and business meanings **must be confirmed by the engineer**.

### Phase 5 — Implementation and Verification

**Goal:** ship the migrated code and prove behavior matches.

**Actions:**

- Migrate the core logic (reuse / rewrite / adapt)
- Build the adaptation layer if needed
- Complete unit and interface tests
- Run legacy-vs-target interface comparison (same input, compare output)
- Compare DB write results
- Compare key logs and monitoring metrics
- Integrate with upstream callers end-to-end

**Artifacts:**

- Migrated code with tests
- Interface comparison report
- Integration verification record

**AI can assist with:**

- Drafting test cases from interface definitions
- Scaffolding Mapper / Converter code from the field map
- Diffing JSON shapes between legacy and target responses

> ⚠️ Permission checks, transaction boundaries, idempotency, and DB write safety **must be reviewed by the engineer**.

### Phase 6 — Rollout and Retrospective

**Goal:** ship safely and turn this migration into reusable assets.

**Actions:**

- Define gray strategy (traffic %, user cohort, feature flag)
- Prepare monitoring (error rate, latency, business KPIs)
- Define rollback triggers and exact procedure
- Execute gray rollout; watch core metrics
- After full cut-over, run a retrospective; capture issues and lessons
- Update checklists, mapping templates, and document templates

**Artifacts:**

- Rollout plan (gray + rollback)
- Monitoring dashboard config
- Retrospective notes
- Updated templates / standards

**AI can assist with:**

- Generating the pre-release checklist
- Drafting retrospective notes
- Updating methodology docs and templates

## 4. AI assistance scope

### ✅ Suitable for AI

| Phase | What AI can do |
| ----- | -------------- |
| Legacy understanding | Read legacy code; summarize business flow |
| Interface mapping | Extract input / output; draft interface docs |
| Field comparison | Diff legacy vs target DTO / VO / Entity |
| Test generation | Draft test cases from interface definitions |
| Code generation | Scaffold Converter / Mapper code |
| Checklist generation | Produce migration checklists from this methodology |
| Doc cleanup | Draft retrospectives; update templates |
| Similar modules | Reuse prior migration patterns |

### ❌ Must be confirmed by a human engineer

| Type | Why |
| ---- | --- |
| Business semantics | Hidden rules and history are invisible to AI |
| State transitions | Errors here cause direct business breakage |
| DB write safety | Irreversible; data integrity at stake |
| Permission / transaction / idempotency | Security-sensitive; AI output is not trustable by itself |
| Rollout strategy | Requires production context |
| Final acceptance | Accountability for behavior must be human |

## 5. Final summary

This methodology delivers an **engineer-led, AI-assisted** framework for migrating business modules. Its core idea: migration is not text transport — it is the re-landing of business capability in a new system with semantic consistency. The six phases (goal → understanding → dependencies → mapping → implementation → rollout) structure the process so that every step has a clear goal, traceable artifacts, and verifiable acceptance criteria. AI helps with reading, diffing, drafting, and generation; engineers retain authority over semantics, safety, and rollout. Each migration leaves behind reusable assets, making the next one cheaper.
