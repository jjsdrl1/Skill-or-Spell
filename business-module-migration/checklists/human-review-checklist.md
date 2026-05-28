# Human Review Checklist

Items that **cannot** be discharged by AI or automated checks. Each requires a named human owner. Sign off before the next phase begins.

> Treat this as an audit log. Initials + date next to each box.

## Business Semantics

- [ ] The migrated capability **means the same thing** to the business as the legacy one
- [ ] Every field's business definition is unchanged or the change is documented and accepted
- [ ] Every status's business meaning is preserved
- [ ] Implicit business rules (only known to legacy owners) are captured and re-implemented
- [ ] Owner: `<name>` / Date: `<YYYY-MM-DD>`

## State Transitions

- [ ] The target state-transition diagram is complete and reviewed
- [ ] Every legacy-permitted transition is permitted in target (or explicitly removed with sign-off)
- [ ] Every legacy-forbidden transition is forbidden in target
- [ ] Edge transitions (operator override, system recovery) audited
- [ ] Owner: `<name>` / Date: `<YYYY-MM-DD>`

## Data Safety

- [ ] No irreversible legacy write is left without an audit record
- [ ] No target write can corrupt legacy-readable data during dual-write
- [ ] Backfill plan reviewed for historical data
- [ ] PII handling reviewed and unchanged or strengthened
- [ ] Owner: `<DBA / name>` / Date: `<YYYY-MM-DD>`

## Permission Logic

- [ ] Authorization rules reproduced; no role gains new privileges
- [ ] Service-to-service auth verified end-to-end
- [ ] Multi-tenant isolation verified
- [ ] Sensitive operations require the same approvals as legacy
- [ ] Owner: `<security / name>` / Date: `<YYYY-MM-DD>`

## Transaction Logic

- [ ] Atomic operations remain atomic
- [ ] Transactions are not widened to cover unrelated writes
- [ ] Long-running transactions avoided
- [ ] Isolation level matches legacy where business correctness depends on it
- [ ] Owner: `<tech lead / name>` / Date: `<YYYY-MM-DD>`

## Idempotency Logic

- [ ] Idempotency token contract preserved or migrated with caller consent
- [ ] Duplicate-request behavior verified across all entry points
- [ ] Token storage outlives caller retry windows
- [ ] No race window between token-persist and entity-persist
- [ ] Owner: `<tech lead / name>` / Date: `<YYYY-MM-DD>`

## Historical Data Compatibility

- [ ] Historical records readable through target API
- [ ] Historical records with unusual states handled
- [ ] Soft-deleted, archived, or anonymized records handled
- [ ] Re-processing of historical records (if any) is safe
- [ ] Owner: `<DBA / name>` / Date: `<YYYY-MM-DD>`

## Rollout Risks

- [ ] Gray schedule fits business calendar (no freeze conflicts)
- [ ] Capacity headroom confirmed on target and downstream services
- [ ] Comparison harness coverage is sufficient for the business risk
- [ ] On-call has runbook access during entire gray window
- [ ] Owner: `<SRE / name>` / Date: `<YYYY-MM-DD>`

## Rollback Plan

- [ ] Rollback steps are precise (commands, flag names, expected timings)
- [ ] Rollback drilled successfully in staging within the last `<N>` weeks
- [ ] Rollback owner identified and trained
- [ ] Data preserved during rollback (no destructive ops)
- [ ] Owner: `<on-call lead / name>` / Date: `<YYYY-MM-DD>`

## Final Acceptance Decision

- [ ] All other checkboxes above are signed
- [ ] Test plan and migration checklist are complete
- [ ] Comparison harness results are acceptable
- [ ] Business owner signs migration as complete
- [ ] Owner: `<business owner / name>` / Date: `<YYYY-MM-DD>`

---

> AI assistance is a draft contributor only. The owners listed above are accountable for the listed items.
