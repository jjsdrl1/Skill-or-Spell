# Worked Example — Migrating the Order Refund Module

> Fictional but realistic. Demonstrates how to use this skill end-to-end. All companies, services, and field names are invented.

## Context

We are migrating the **Order Refund** capability from `legacy-order-service` (a monolithic Java service) to `order-service-v2` (a Kotlin microservice with a cleaner domain model). Driver: legacy-order-service is scheduled for decommission by end of Q3. Refund traffic is ~15 rps peak.

This example walks through all six phases and shows what the five output documents look like in practice. The contents are abbreviated — real artifacts would be longer.

---

## Phase 1 — Migration Goal Confirmation

`migration-analysis.md` (excerpt)

- **Module:** `order-refund`
- **Driver:** Sunset of `legacy-order-service` by end of Q3.
- **Definition of Done:**
  - 100% of refund traffic served by `order-service-v2`
  - 7-day post-cutover soak with no regressions
  - `legacy-order-service` refund endpoints return `410 Gone`
- **In scope:** create refund, query refund, cancel refund.
- **Out of scope:** refund-related accounting export (handled by a separate migration).
- **Acceptance criteria:** legacy-vs-target comparison `equiv ≥ 99.9%` on main flow; exception flows differ only by mapped code.
- **Top risks:**
  - State-semantic drift on legacy status `9 UNKNOWN`
  - Idempotency-key format change (legacy custom → target standard)
  - Dual-write reconciliation lag during gray

---

## Phase 2 — Legacy System Understanding

Legacy entry point: `com.example.legacy.order.refund.RefundController` (paths shortened).

Main flow (cited):

1. Validate idempotency key — `RefundController#create:42`
2. Lookup order via `OrderRepository#findByOrderNo:118`
3. Validate refundable amount — `RefundService#validate:75`
4. Reserve idempotency — `IdempotencyDao#put:30`
5. Insert `orders.refund` row with status `0 INIT` — `RefundService#create:140`
6. Submit to bank via `BankClient#refund:200` (sync)
7. On success, update to `2 SUCCESS`; on failure to `3 FAIL`; on timeout to `9 UNKNOWN` — `RefundService#callBank:230`
8. Emit Kafka `refund.created` event — `RefundService#emit:300`

Exception handling (cited):

- Duplicate idempotency key → returns existing record (200)
- Order not found → returns code `R001` (404 semantically; HTTP 200 body with code)
- Amount exceeds order total → `R002`
- Bank timeout exhausts retries → status `9 UNKNOWN`, ops alert raised

Non-obvious special handling:

- `extJson` is parsed lazily in 3 different consumers; nested objects appear in production.
- `creator` field is sometimes overwritten by an admin-side patch script (legacy hack).
- Status `4 CLOSED` only set by an internal admin tool, not the API.

**Engineer-confirmed?** Yes (`@alice` reviewed the AI summary against the source on 2026-04-12).

---

## Phase 3 — Dependency Map

`dependency-map.md` (excerpt)

### Upstream callers

| Caller | Channel | Endpoint | Owner | Cut-over |
| ------ | ------- | -------- | ----- | -------- |
| `storefront-bff` | REST | `POST /api/refund/create` | Web team | Re-point base URL |
| `partner-gateway` | REST | `POST /api/refund/create` | Partners team | Per-partner gray |
| `ops-console` | REST | `POST /api/refund/cancel` | Ops team | Manual cut-over |
| `refund-reconciler` | Cron | Nightly query | Finance team | Re-point to v2 read API |

### Downstream

| Service | Purpose | Replacement in v2 |
| ------- | ------- | ----------------- |
| `user-service` v1 | identity lookup | Same |
| Bank gateway | settlement | Same (sandbox env stays the same) |
| Kafka `refund.created` | event fan-out | Same topic; new producer |

### DB

| Legacy table | Target table | Strategy |
| ------------ | ------------ | -------- |
| `orders.refund` | `refunds.refund` | Dual-write during gray; reconciliation job |
| `orders.audit_log` | `refunds.audit_log` | Dual-write |

### Hidden dependencies surfaced

- `extJson` parsed by `report-service` daily job → must continue producing the same JSON shape during dual-write.
- Internal admin tool writes status `4 CLOSED` directly to legacy DB → blocked for the gray window (ops agreement).

---

## Phase 4 — Mapping Table

`mapping-table.md` (excerpt)

### Field mapping

| Legacy | Target | Conversion |
| ------ | ------ | ---------- |
| `refundId` | `refund_id` | identity |
| `orderNo` | `order_id` | identity (rename) |
| `amountCents` (`Long`) | `amount` (`Decimal(18,2)`) | / 100, half-up |
| `createTime` (epoch ms) | `created_at` (ISO-8601 UTC) | tz conversion |
| `reasonCode` (`Int`) | `reason` (`Enum<RefundReason>`) | per enum table |
| `extJson` (`String`) | `metadata` (`Map<String,String>`) | parse + flatten; nested rejected |
| `remark` | `note` | truncate 500 |

### Status mapping

| Legacy | Target | Notes |
| ------ | ------ | ----- |
| `0 INIT` | `PENDING` | unchanged semantics |
| `1 PROCESSING` | `IN_PROGRESS` | unchanged |
| `2 SUCCESS` | `SUCCEEDED` | unchanged |
| `3 FAIL` | `FAILED` | unchanged |
| `4 CLOSED` | `CANCELLED` | unchanged |
| `9 UNKNOWN` | `IN_PROGRESS` + `requires_reconciliation=true` | **Human-confirmed (product, 2026-04-15)** |

### API mapping

| Legacy | Target |
| ------ | ------ |
| `POST /api/refund/create` | `POST /v2/refunds` (new shape) |
| `GET /api/refund/{id}` | `GET /v2/refunds/{id}` |
| `POST /api/refund/cancel?id=...` | `POST /v2/refunds/{id}/cancel` |

### Human confirmation items

- [x] Decimal precision is sufficient — `@alice` 2026-04-15
- [x] `metadata` flat-map rejection acceptable — `@bob` 2026-04-15 (one partner notified)
- [x] `Idempotency-Key` length 64 acceptable — `@partners-team` 2026-04-16
- [x] Status `9 UNKNOWN` mapping — `@product-owner` 2026-04-15

---

## Phase 5 — Test Plan & Verification

`test-plan.md` (excerpt)

### Comparison harness

- Fixture set: 250 representative requests (anonymized from staging access logs).
- Run: both legacy and v2 receive each request; outputs and DB writes are diffed.
- Pass: main-flow `equiv ≥ 99.9%`; exception-flow only differs by mapped code.

### Result of staging run (2026-05-05)

| Stage | Main flow equiv | Exception flow equiv | Notes |
| ----- | --------------- | -------------------- | ----- |
| First pass | 96.4% | 88.0% | `metadata` flattening edge cases |
| After fix #1 | 99.6% | 95.2% | timestamp rounding fixed |
| After fix #2 | 99.95% | 100% (mapped) | bank-timeout retry policy aligned |

Sign-off: `@alice`, `@bob`, `@product-owner` 2026-05-10.

---

## Phase 6 — Rollout & Rollback

`rollout-plan.md` (excerpt)

### Stages

| Stage | Traffic | Cohort | Window |
| ----- | ------- | ------ | ------ |
| Shadow | 0% (mirror) | All | 2026-05-12 → 2026-05-13 |
| Canary | 1% | internal tenants | 2026-05-13 → 2026-05-14 |
| Gray 10% | 10% | hash(tenant_id) | 2026-05-14 → 2026-05-16 |
| Gray 50% | 50% | hash(tenant_id) | 2026-05-16 → 2026-05-18 |
| Full | 100% | All | 2026-05-18 → ... |
| Soak | 100% | All | 7 days |
| Legacy read-only | — | All | 2026-05-25 |

Cut-over windows avoid Friday afternoon and the finance close window (last day of month).

### Rollback steps

1. Set `refund.route_v2=off` for all cohorts (flag-flip propagation ≤ 30s).
2. Confirm v2 traffic drops to ~0 within 1 minute.
3. Confirm legacy traffic returns to baseline.
4. Keep `dual_write` ON for diagnostic data.
5. Open incident, freeze gray progression.

Rollback drill executed 2026-05-09 in staging: 3min 12s total recovery time.

### Monitoring & alerts

- `refund.errors > 1%` (5-min) → P1
- `refund.shadow_diff > 0.5%` (5-min) → P1, blocks next gray step
- `bank.timeout` spike → P1
- Dashboard: `<link>`

---

## Human Review Items (this migration)

- [x] Business semantics — `@product-owner` 2026-04-15
- [x] State transitions — `@alice` (tech lead) 2026-04-15
- [x] Data safety / dual-write plan — `@dba` 2026-04-20
- [x] Permission logic — `@security` 2026-04-22
- [x] Transaction logic — `@alice` 2026-04-22
- [x] Idempotency logic — `@alice` 2026-04-22
- [x] Historical data — `@dba` 2026-04-25
- [x] Rollout risks — `@sre` 2026-05-08
- [x] Rollback plan — `@on-call-lead` 2026-05-09
- [ ] Final acceptance — pending post-soak `@product-owner`

---

## Lessons learned (for the next migration)

- `extJson` flattening tripped two partners. Next time, run a fixture-based compatibility report against caller-supplied payloads before locking the mapping.
- The legacy admin tool writing status `4 CLOSED` directly to the DB was not in any doc. Found by SQL audit. **Action:** add "DB-direct writers" to the `dependency-map-template.md`.
- The rollback drill caught a missing dashboard refresh — added to the pre-release checklist.

These updates have been folded into `templates/dependency-map-template.md` and `checklists/migration-checklist.md`.
