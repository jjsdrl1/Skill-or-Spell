# Migration Checklist

Run at every phase boundary, not only at the end. Each box is **done** only when the listed artifact or verification exists.

## Business Main Flow

- [ ] Legacy main flow documented with `file:line` citations
- [ ] Target implementation covers every legacy main-flow step
- [ ] No legacy main-flow step silently dropped
- [ ] Side effects on persistence match legacy order and atomicity
- [ ] Main flow verified end-to-end in a staging environment

## Exception Flow

- [ ] All legacy validation errors mapped to target error codes
- [ ] Downstream-failure handling preserved (timeouts, retries, degradations)
- [ ] Compensating actions preserved (or explicitly replaced)
- [ ] Concurrency conflicts behave the same (last-writer-wins vs first-writer-wins)
- [ ] Soft-delete / cancel semantics preserved

## API Input / Output

- [ ] All public endpoints in scope have target equivalents
- [ ] Request schema differences documented and accepted
- [ ] Response schema differences documented and accepted
- [ ] Auth headers preserved or migration plan in place
- [ ] Pagination, sorting, and filtering behave the same

## Field Mapping

- [ ] All legacy fields appear in `mapping-table.md` (or marked dropped + why)
- [ ] All target fields sourced from legacy or marked derived
- [ ] Type coercions explicit (money, timestamps, identifiers)
- [ ] Encoding preserved (Unicode, locale, time zones)
- [ ] Truncation and null-handling rules documented

## Status and Enum Mapping

- [ ] Every legacy status mapped to a target status
- [ ] Semantic alignment verified (not just value alignment)
- [ ] State-transition diagram drawn for target
- [ ] Illegal transitions explicitly rejected in target
- [ ] Unknown legacy enum values handled (fallback or error)

## Error Codes

- [ ] All legacy error codes mapped
- [ ] HTTP status codes consistent with the platform standard
- [ ] Error message i18n preserved or replanned
- [ ] Dashboards and alerts that depend on legacy codes updated

## Permission Checks

- [ ] Every legacy authorization rule reproduced in target
- [ ] No accidental privilege escalation introduced
- [ ] Multi-tenant isolation preserved (or strengthened)
- [ ] Service-to-service auth (mTLS, JWT) configured in target

## Transaction Boundary

- [ ] Same set of operations remains atomic
- [ ] No accidental widening (covering unrelated writes)
- [ ] No accidental narrowing (lost atomicity for related writes)
- [ ] Isolation level matches legacy where it matters
- [ ] Long-running transactions avoided

## Idempotency

- [ ] Idempotency token contract preserved (header name, format, TTL)
- [ ] Duplicate-request behavior matches legacy
- [ ] Token-store outlives caller retry window
- [ ] No race window between persist-token and persist-record

## Database Read / Write

- [ ] Queries use appropriate indexes (no full scans)
- [ ] Writes obey existing constraints (unique, FK, CHECK)
- [ ] Dual-write path tested (legacy + target both write)
- [ ] Reconciliation job in place and verified
- [ ] Backfill strategy defined for historical data

## External Dependency Failure Handling

- [ ] Timeouts configured for every external call
- [ ] Retries are bounded and idempotent
- [ ] Circuit breakers or bulkheads in place
- [ ] Degradation path verified
- [ ] Third-party rate limits respected

## Logging and Monitoring

- [ ] Every business event logged with `trace_id` and entity ID
- [ ] Trace propagation works end-to-end
- [ ] Core metrics emitted and graphed
- [ ] Alerts wired with thresholds reviewed
- [ ] PII-handling rules followed in logs

## Test Coverage

- [ ] Unit tests cover Mapper / Converter at 100%
- [ ] API tests cover main flow and exception flow
- [ ] Integration tests cover each downstream dependency
- [ ] Comparison harness runs against fixture set
- [ ] Performance tests confirm no p95 regression

## Legacy vs Target Result Comparison

- [ ] Shadow traffic mirror runs without errors
- [ ] Main-flow comparison: ≥ 99.9% equivalent
- [ ] Exception-flow comparison: only mapped-code differences
- [ ] DB write comparison: row-by-row match (within documented tolerances)
- [ ] Log / metric comparison: no missing events on target

## Rollout and Rollback

- [ ] Feature flags created and tested
- [ ] Gray schedule defined and approved
- [ ] Rollback steps drilled in staging
- [ ] On-call rota covers gray window
- [ ] Legacy decommission criteria documented (not executed yet)
- [ ] Post-100% soak period planned
