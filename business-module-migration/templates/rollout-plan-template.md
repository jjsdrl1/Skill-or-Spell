# Rollout Plan — `<module-name>`

> Rollout is incremental. Rollback must be drilled, not improvised.

## 1. Rollout Strategy

| Stage | Traffic | Duration | Cohort | Exit criteria |
| ----- | ------- | -------- | ------ | ------------- |
| Shadow | 0% (mirror only) | 1 day | All | Comparison harness `equiv ≥ 99.9%` |
| Canary | 1% | 1 day | Internal / dogfood tenants | Error rate ≤ baseline; p95 ≤ baseline + 10% |
| Gray 10% | 10% | 2 days | Hash by `tenant_id` | Same as Canary |
| Gray 50% | 50% | 2 days | Hash by `tenant_id` | Same as Canary |
| Full | 100% | — | All | Stable for 48h before legacy decommission |

Cut-over scheduling avoids: `<freeze windows / business peak hours>`.

## 2. Feature Flags

| Flag | Owner | Default | Purpose |
| ---- | ----- | ------- | ------- |
| `refund.route_v2` | platform | off | Per-tenant routing of refund traffic to v2 |
| `refund.dual_write` | platform | on (during gray) | Write to both legacy and target DB |
| `refund.shadow_compare` | platform | on (during gray) | Mirror traffic into target and compare |
| `refund.legacy_read_only` | platform | off | Once on, legacy refuses writes |

Flag flip plan:

1. Enable `dual_write` and `shadow_compare` before Shadow stage.
2. Flip `route_v2` per cohort per the table above.
3. Once at 100% for 48h, flip `legacy_read_only=on`.
4. Disable `dual_write` once reconciliation is clean for `<N>` days.

## 3. Monitoring Metrics

| Metric | Source | Threshold |
| ------ | ------ | --------- |
| `refund.requests` | service | informational |
| `refund.errors` (rate) | service | < 1% (5-min window) |
| `refund.latency` (p95) | service | ≤ baseline + 10% |
| `refund.dual_write_diff` | comparator | ≤ 0.1% (5-min window) |
| `refund.shadow_diff` | comparator | ≤ 0.1% (5-min window) |
| Downstream `bank.timeout` | bank client | < legacy baseline |
| DB `refunds.refund` row delta | reconciler | matches legacy within ε per hour |

Dashboards: `<link to dashboard>`.

## 4. Alert Rules

| Alert | Condition | Severity | Action |
| ----- | --------- | -------- | ------ |
| Error rate spike | `refund.errors > 1%` for 5 min | P1 | Page on-call; consider rollback |
| Latency regression | `p95 > baseline + 25%` for 10 min | P2 | Investigate; consider scaling |
| Dual-write divergence | `dual_write_diff > 0.5%` for 5 min | P1 | Halt traffic increase; investigate |
| Shadow comparison divergence | `shadow_diff > 0.5%` for 5 min | P1 | Block next gray step |
| Bank gateway error spike | `bank.errors > baseline + 50%` | P1 | Confirm with bank; may not be migration-caused |

## 5. Rollback Triggers

Any one of the following triggers an immediate rollback:

- Error rate > 5% sustained for 5 minutes
- P1 alert for dual-write divergence > 1%
- A confirmed data-integrity bug in the target system
- Manual call from `<on-call lead / business owner>`

## 6. Rollback Steps

> Goal: traffic back on legacy within 5 minutes. Pre-drilled in staging.

1. Set `refund.route_v2 = off` for all cohorts (flag flip; takes ≤ 30s to propagate).
2. Verify `refund.requests` on v2 drops to ~0 within 1 minute.
3. Verify legacy `refund.requests` returns to expected baseline.
4. Leave `dual_write` ON to preserve target-side data while diagnosing.
5. Open incident ticket; freeze further gray progression.
6. Diagnose using the comparison harness output and target service logs.
7. Decide: fix forward (next gray step paused until fix is verified) vs. abort migration.

Rollback owner: `<role / individual>`. Backup: `<role / individual>`.

Drill cadence: at least once before Canary; again before Full.

## 7. Pre-release Checklist

- [ ] Migration analysis, dependency map, mapping table, test plan, rollout plan all reviewed and signed off
- [ ] Comparison harness runs clean against staging baseline
- [ ] All upstream callers ack the rollout window
- [ ] Dashboards and alerts deployed
- [ ] Rollback drill completed in staging
- [ ] On-call rota covers the entire gray-rollout window
- [ ] DBA confirms dual-write capacity headroom
- [ ] SRE confirms target service capacity headroom
- [ ] Legacy decommission criteria documented (not executed yet)

## 8. Post-release Observation Items

- [ ] Daily review of comparison harness diff during gray
- [ ] Daily review of dual-write reconciliation report
- [ ] Hourly review during the first 4 hours after each gray step
- [ ] No regression in business KPIs (refund success rate, mean refund latency)
- [ ] No regression in downstream consumers' SLO
- [ ] Post-100% soak: 48 hours stable before flipping `legacy_read_only=on`
- [ ] Post-decommission: 7 days before removing legacy code

## 9. Human Review Required

- [ ] Tech lead signs off on the gray traffic schedule
- [ ] SRE signs off on monitoring and alert thresholds
- [ ] On-call signs off on the rollback runbook
- [ ] Business owner signs off on cut-over windows and decommission criteria
