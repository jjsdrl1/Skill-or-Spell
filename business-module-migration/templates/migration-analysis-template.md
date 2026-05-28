# Migration Analysis — `<module-name>`

> Replace every `<placeholder>` and `TODO` before review. Items marked **Human Confirmation Required** must not be auto-filled.

## 1. Module Name

`<module-name>`

## 2. Migration Goal

- **Driver:** `<why this migration exists — sunset, decoupling, compliance, etc.>`
- **Definition of Done:** `<what must be true to call this migration complete>`
- **Target completion:** `<YYYY-MM-DD or milestone>`

## 3. Legacy System Location

| Aspect | Value |
| ------ | ----- |
| Service name | `<legacy-service>` |
| Repo / path | `<repo>:<path>` |
| Primary interface | `<REST endpoint / RPC method / event topic>` |
| Owners (current) | `<team / individuals>` |

## 4. Target System Location

| Aspect | Value |
| ------ | ----- |
| Service name | `<target-service>` |
| Repo / path | `<repo>:<path>` |
| Primary interface | `<REST endpoint / RPC method / event topic>` |
| Owners (new) | `<team / individuals>` |

## 5. In Scope

- `<capability A>`
- `<capability B>`
- `<capability C>`

## 6. Out of Scope

- `<capability X — kept in legacy / handled by another migration>`
- `<capability Y>`

## 7. Core Business Capability

One-sentence description: `<what this module is responsible for in the business>`.

Domain context: `<the business domain — order, billing, identity, inventory, etc.>`.

## 8. Main Flow

Numbered, normal-path sequence:

1. `<step — input + actor>`
2. `<step — primary action + side effect>`
3. `<step — persistence>`
4. `<step — outbound notification / response>`

> Cite legacy code with `file:line` where possible.

## 9. Exception Flow

| # | Trigger | Legacy behavior | Notes |
| - | ------- | --------------- | ----- |
| 1 | `<validation failure>` | `<rejected with code X>` | `<message i18n?>` |
| 2 | `<downstream timeout>` | `<retry N times, then degrade>` | `<idempotency key>` |
| 3 | `<duplicate request>` | `<short-circuit by idempotency key>` | `<TTL?>` |
| 4 | `<partial failure>` | `<compensating action>` | `<async or sync?>` |

## 10. Acceptance Criteria

- [ ] Legacy-vs-target output matches for all main-flow test cases
- [ ] Legacy-vs-target DB writes match for all main-flow cases
- [ ] All exception flows return the same business outcome
- [ ] All upstream callers integrated end-to-end
- [ ] Monitoring shows no regression in error rate or latency during gray release
- [ ] Rollback drill executed successfully in staging
- [ ] Sign-off from `<tech lead>` and `<product owner>`

## 11. Risks

| Risk | Likelihood | Impact | Mitigation |
| ---- | ---------- | ------ | ---------- |
| `<state-semantic drift>` | M | H | Explicit state-mapping review (see `mapping-table.md`) |
| `<data loss during cut-over>` | L | H | Dual-write window + reconciliation job |
| `<missed downstream consumer>` | M | M | Dependency map review with platform team |
| `<rollback path untested>` | L | H | Staging drill before gray release |

## 12. Human Review Required

- [ ] Business owner confirms scope (in / out) is correct
- [ ] Tech lead confirms acceptance criteria are sufficient
- [ ] On-call confirms rollback plan is real
- [ ] Owners of upstream callers acknowledge the migration window
