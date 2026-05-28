# Test Plan — `<module-name>`

> Completion is verified results, not committed code. This plan must include legacy-vs-target comparison.

## 1. Coverage Targets

| Layer | Target | Owner |
| ----- | ------ | ----- |
| Unit | ≥ `<N>`% line, 100% on Mapper / Converter | dev |
| API | All public endpoints, success + 4xx + 5xx | dev |
| Integration | All downstream dependencies stubbed + one real-deps suite | dev / SRE |
| Legacy-vs-target | All main-flow + critical exception cases | dev |
| Performance | p95 latency ≤ legacy + `<X>%` | SRE |

## 2. Unit Tests

| # | Component | Cases |
| - | --------- | ----- |
| U1 | Field mapper | each field, boundary lengths, null handling, type coercion |
| U2 | Status mapper | each legacy state, unknown state, illegal transitions |
| U3 | Validation | min / max amount, required headers, idempotency-key format |
| U4 | Conversion rules | money rounding, timestamp tz, enum fallback |
| U5 | Error mapping | each legacy code → target code |

## 3. API Tests

| # | Endpoint | Scenario | Expected |
| - | -------- | -------- | -------- |
| A1 | `POST /v2/refunds` | Valid request, eligible order | 201 + `refund_id` + `status=PENDING` |
| A2 | `POST /v2/refunds` | Missing `Idempotency-Key` | 400 + `REFUND_IDEMPOTENCY_KEY_REQUIRED` |
| A3 | `POST /v2/refunds` | Duplicate `Idempotency-Key`, same body | 200 + same `refund_id` |
| A4 | `POST /v2/refunds` | Duplicate `Idempotency-Key`, different body | 409 + `REFUND_IDEMPOTENCY_KEY_CONFLICT` |
| A5 | `POST /v2/refunds` | Unknown order | 404 + `REFUND_ORDER_NOT_FOUND` |
| A6 | `POST /v2/refunds` | Amount > order total | 422 + `REFUND_AMOUNT_EXCEEDS_LIMIT` |
| A7 | `GET /v2/refunds/{id}` | Existing | 200 + full object |
| A8 | `GET /v2/refunds/{id}` | Unknown | 404 |
| A9 | `POST /v2/refunds/{id}/cancel` | Cancellable state | 200 + `status=CANCELLED` |
| A10 | `POST /v2/refunds/{id}/cancel` | Terminal state | 409 + `REFUND_INVALID_STATE` |

## 4. Integration Tests

| # | Scope | Strategy |
| - | ----- | -------- |
| I1 | Real `user-service` lookup | Hit staging instance |
| I2 | Real `inventory-v2` reservation | Hit staging instance |
| I3 | Bank gateway sandbox | Mock or sandbox env |
| I4 | Kafka publish + consume | In-memory Kafka or test cluster |
| I5 | DB write path | Real test DB, transactional rollback |
| I6 | Idempotency under retry | Replay caller request 10x, expect 1 refund |
| I7 | Concurrency | 50 concurrent requests, distinct keys, no DB deadlock |

## 5. Legacy vs Target Result Comparison

For each comparison case:

1. Send the same request to legacy and target.
2. Compare HTTP status, response body (after field renormalization), and DB rows written.
3. Diff is logged; only semantic differences fail the case.

### Main flow cases

| # | Input | Compare |
| - | ----- | ------- |
| C1 | Standard refund, full amount | Status, refund_id presence, audit_log row |
| C2 | Standard refund, partial amount | Same + amount value |
| C3 | Refund with metadata | Metadata round-trip |
| C4 | Refund with non-ASCII `note` | Encoding preserved |

### Exception flow cases

| # | Input | Compare |
| - | ----- | ------- |
| C5 | Order does not exist | Same error semantics (mapped code) |
| C6 | Amount exceeds limit | Same error semantics |
| C7 | Duplicate idempotency key | Same refund_id returned |
| C8 | Downstream bank timeout | Same end-state after retry policy |

### Comparison harness

- Script: `scripts/legacy-vs-target.{sh,py}`
- Input: a fixture file of representative requests
- Output: a CSV diff report (`legacy_status`, `target_status`, `equiv`, `notes`)
- Pass criterion: 100% of main-flow rows `equiv=true`; exception flow allows only mapped-code differences

## 6. Main Flow Test Cases

1. Customer requests refund within window → SUCCEEDED
2. Operator-initiated refund → SUCCEEDED with `created_by` set to operator
3. Partial refund of a multi-item order → SUCCEEDED with `amount` < order total
4. Subsequent refund on the same order, total within limit → SUCCEEDED
5. Idempotent retry of (1) → returns same refund

## 7. Exception Flow Test Cases

1. Refund on a cancelled order → 409
2. Refund amount > remaining refundable amount → 422
3. Bank rejects (sandbox) → FAILED
4. Bank timeout once → retry → SUCCEEDED
5. Bank timeout exhausted → IN_PROGRESS with `requires_reconciliation=true`
6. Concurrent refund + cancel race → one fails with INVALID_STATE
7. Malformed metadata (nested > depth 1) → 400

## 8. Boundary Test Cases

- Amount = 0 → 422 (per spec)
- Amount = 0.01 → SUCCEEDED
- Amount = `max(Decimal(18,2))` → 422 (per business cap)
- Idempotency-Key length 1 → 400
- Idempotency-Key length 64 → 200
- Idempotency-Key length 65 → 400
- `note` length 500 → 200, no truncation warning
- `note` length 501 → 200, with truncation warning logged

## 9. Database Result Verification

| Table | What to compare | Tolerated diff |
| ----- | --------------- | -------------- |
| `refunds.refund` | Row count, status, amount, created_at | created_at within ±2s |
| `refunds.audit_log` | Action sequence per refund_id | timestamps within ±2s |
| Legacy `orders.refund` | Row count during dual-write | exact match |

Verification script: `scripts/db-compare.{sh,py}`.

## 10. Logging and Monitoring Verification

- Each API call writes a structured log line with `trace_id`, `refund_id`, `status`.
- Trace propagation works for all outbound calls (`user-service`, `inventory-v2`, bank gateway).
- Metrics emitted: `refund.created`, `refund.failed`, `refund.latency`, `refund.duplicate`.
- Alerts wired:
  - error rate > 1% over 5 min
  - p95 latency > `<threshold>` over 10 min
  - `refund.failed` > 0 (paged for first 24h of gray release only)

## 11. Human Review Required

- [ ] Product confirms exception-flow semantics match business intent
- [ ] SRE confirms metric / alert thresholds
- [ ] DBA confirms DB comparison tolerance windows
- [ ] On-call confirms the comparison harness reports are reviewed daily during gray
