# Dependency Map — `<module-name>`

> Goal: every inbound and outbound dependency surfaced before implementation begins. Items not in this map cannot be assumed safe.

## 1. Upstream Callers

| Caller | Channel | Endpoint / Topic | Volume (req/s peak) | Owner | Cut-over requirement |
| ------ | ------- | ---------------- | ------------------- | ----- | -------------------- |
| `<service A>` | REST | `POST /v1/...` | `<rps>` | `<team>` | `<sync change / compat shim>` |
| `<service B>` | Async / MQ | `<topic>` | `<rps>` | `<team>` | `<topic rename / fan-out>` |
| `<cron job>` | Scheduled | `<schedule>` | `<runs/day>` | `<team>` | `<re-point endpoint>` |
| `<internal admin tool>` | REST | `<endpoint>` | low | `<team>` | `<manual cut-over>` |

## 2. Downstream Services

| Service | Call type | Endpoint / Method | Purpose | SLA dependency |
| ------- | --------- | ----------------- | ------- | -------------- |
| `<user-service>` | REST | `GET /users/:id` | Identity lookup | `<latency budget>` |
| `<inventory-service>` | gRPC | `Reserve()` | Stock hold | `<idempotency>` |
| `<payment-gateway>` | REST | `<endpoint>` | Capture | `<timeout / retry rule>` |

## 3. Database Dependencies

| Database / table | Read | Write | Volume | Notes (indexes, sharding, multi-writer) |
| ---------------- | ---- | ----- | ------ | --------------------------------------- |
| `orders.refund` | ✅ | ✅ | `<rows>` | PK = refund_id, sharded by order_id |
| `orders.audit_log` | — | ✅ | append-only | retention `<N>` days |
| `users.account_balance` | ✅ | — | low | read replica only |

## 4. Cache Dependencies

| Cache | Key pattern | TTL | Purpose | Coherence concern |
| ----- | ----------- | --- | ------- | ----------------- |
| Redis | `refund:status:<id>` | `<TTL>` | Status short-circuit | Invalidation on update |
| Redis | `idem:refund:<key>` | `<TTL>` | Idempotency token | Must outlive caller retry window |

## 5. Configuration Dependencies

| Config / flag | Source | Default | Usage |
| ------------- | ------ | ------- | ----- |
| `refund.max_amount` | config service | `<value>` | Per-request validation |
| `refund.enable_async` | feature flag | `<bool>` | Sync vs async processing |
| `refund.partner_routing` | dynamic config | `<map>` | Partner-specific routing |

## 6. Message Queue Dependencies

| MQ system | Topic / Queue | Direction | Schema | Consumer / Producer | Notes |
| --------- | ------------- | --------- | ------ | ------------------- | ----- |
| Kafka | `refund.created` | Produce | Avro v3 | Multiple consumers | At-least-once |
| Kafka | `payment.refunded` | Consume | Avro v2 | Single-partition? | Replay safe? |
| RabbitMQ | `refund.retry` | Both | JSON | Self-DLQ | Backoff schedule |

## 7. Third-party Dependencies

| Provider | Purpose | Auth | Rate limit | Failure mode |
| -------- | ------- | ---- | ---------- | ------------ |
| `<bank gateway>` | Refund settlement | mTLS | `<rps>` | Degrade to manual |
| `<fraud SaaS>` | Risk check | API key | `<rps>` | Fail-open / fail-closed? |

## 8. Target System Mapping

For each row above, record how it maps in the new system.

| Dependency | Status in target | Action required |
| ---------- | ---------------- | --------------- |
| `<service A>` | Same | Re-point base URL |
| `<inventory-service>` | Replaced by `<inventory-v2>` | Adapter + parity test |
| `orders.refund` | Renamed `refunds.refund` | Migration script + dual-write |
| `Redis refund:status:*` | New cluster | Key warming during gray |
| `refund.enable_async` | Replaced by `refund.processing_mode` | Flag rename in caller code |

## 9. Adaptation Required

| Area | Adaptation | Owner | Risk |
| ---- | ---------- | ----- | ---- |
| API contract | New JSON shape (see `mapping-table.md`) | `<team>` | M |
| Idempotency token format | UUID v7 instead of legacy custom | `<team>` | M |
| Error taxonomy | Mapped to platform-wide codes | `<team>` | L |
| Outbound webhook | Signature algorithm upgraded | `<team>` | M |

## 10. Human Review Required

- [ ] Platform team confirms downstream services support expected load
- [ ] DBA confirms write path is safe for dual-write window
- [ ] SRE confirms cache TTLs and rate limits are sufficient
- [ ] All listed upstream owners ack the migration window
