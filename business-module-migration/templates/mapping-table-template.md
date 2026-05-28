# Mapping Table — `<module-name>`

> Maps legacy concepts to their target equivalents. Field-name alignment is **not** semantic alignment — always confirm meaning.

## 1. Field Mapping

| Legacy field | Type | Target field | Type | Conversion rule | Confirmed? |
| ------------ | ---- | ------------ | ---- | ---------------- | ---------- |
| `refundId` | `String` (UUID) | `refund_id` | `String` (UUID v7) | Identity; new IDs use v7 going forward | ⬜ |
| `orderNo` | `String` | `order_id` | `String` | Identity (rename only) | ⬜ |
| `amountCents` | `Long` | `amount` | `Decimal(18,2)` | Divide by 100; round half-up | ⬜ |
| `createTime` | `Long` (epoch ms) | `created_at` | `Timestamp` (UTC) | epoch ms → ISO-8601 UTC | ⬜ |
| `creator` | `String` | `created_by` | `String` | Identity | ⬜ |
| `reasonCode` | `Integer` | `reason` | `Enum<RefundReason>` | See enum table below | ⬜ |
| `remark` | `String` | `note` | `String` | Truncate to 500 chars; warn on truncate | ⬜ |
| `extJson` | `String` (JSON blob) | `metadata` | `Map<String,String>` | Parse + flatten; reject if depth > 1 | ⬜ |
| `(none)` | — | `tenant_id` | `String` | Derived from caller auth context | ⬜ |

## 2. Status Mapping

| Legacy status | Legacy semantics | Target status | Target semantics | Confirmed? |
| ------------- | ---------------- | ------------- | ---------------- | ---------- |
| `0 INIT` | Created, not yet submitted | `PENDING` | Awaiting validation | ⬜ |
| `1 PROCESSING` | Sent to bank | `IN_PROGRESS` | Bank ack received | ⬜ |
| `2 SUCCESS` | Settled | `SUCCEEDED` | Terminal: settled | ⬜ |
| `3 FAIL` | Bank rejected | `FAILED` | Terminal: rejected | ⬜ |
| `4 CLOSED` | Operator-closed (rare) | `CANCELLED` | Operator-closed | ⬜ |
| `9 UNKNOWN` | Lost ack from bank | `IN_PROGRESS` + flag | Mapped to IN_PROGRESS with `requires_reconciliation=true` | ⬜ |

**State transition diagram (target):**

```
PENDING → IN_PROGRESS → SUCCEEDED
                     ↘ FAILED
PENDING → CANCELLED
IN_PROGRESS → CANCELLED  (operator override only — restricted)
```

## 3. Enum Mapping

| Legacy enum value | Target enum value | Notes | Confirmed? |
| ----------------- | ----------------- | ----- | ---------- |
| `reasonCode = 1` | `RefundReason.CUSTOMER_REQUEST` | Most common | ⬜ |
| `reasonCode = 2` | `RefundReason.OUT_OF_STOCK` | Inventory issue | ⬜ |
| `reasonCode = 3` | `RefundReason.QUALITY_ISSUE` | Quality complaint | ⬜ |
| `reasonCode = 9` | `RefundReason.OTHER` | Free-text fallback | ⬜ |

## 4. Error Code Mapping

| Legacy code | Legacy message | Target code | Target message | HTTP | Confirmed? |
| ----------- | -------------- | ----------- | -------------- | ---- | ---------- |
| `R001` | "Order not found" | `REFUND_ORDER_NOT_FOUND` | "Order not found" | 404 | ⬜ |
| `R002` | "Amount exceeds limit" | `REFUND_AMOUNT_EXCEEDS_LIMIT` | "Refund amount exceeds order amount" | 422 | ⬜ |
| `R003` | "Duplicate request" | `REFUND_DUPLICATE` | "Refund already exists for this idempotency key" | 409 | ⬜ |
| `R099` | "Internal error" | `REFUND_INTERNAL_ERROR` | "Internal error" | 500 | ⬜ |

## 5. API Path Mapping

| Legacy method + path | Target method + path | Notes |
| -------------------- | -------------------- | ----- |
| `POST /api/refund/create` | `POST /v2/refunds` | Body shape changed (see Section 6) |
| `GET /api/refund/{id}` | `GET /v2/refunds/{id}` | Adds `Idempotency-Key` echo header |
| `POST /api/refund/cancel` | `POST /v2/refunds/{id}/cancel` | RESTful path style |

## 6. Request Parameter Differences

```text
Legacy POST /api/refund/create  body
{
  "orderNo":   "string",
  "amountCents": 123400,
  "reasonCode": 1,
  "remark":    "string",
  "extJson":   "{\"k\":\"v\"}"
}

Target POST /v2/refunds  body
{
  "order_id":  "string",
  "amount":    "1234.00",
  "reason":    "CUSTOMER_REQUEST",
  "note":      "string",
  "metadata":  { "k": "v" }
}

Headers added in target:
  Idempotency-Key:  required, max 64 chars
  X-Tenant-Id:      derived from auth, not required from caller
```

## 7. Response Structure Differences

```text
Legacy response
{
  "code":    "0000",
  "message": "ok",
  "data": {
    "refundId":   "string",
    "status":     0,
    "createTime": 1700000000000
  }
}

Target response
{
  "refund_id":  "string",
  "status":     "PENDING",
  "created_at": "2024-01-01T00:00:00Z",
  "self":       { "href": "/v2/refunds/<id>" }
}

On error:
Legacy:  { "code": "R001", "message": "Order not found" }
Target:  HTTP 4xx/5xx
         { "error": { "code": "REFUND_ORDER_NOT_FOUND",
                       "message": "Order not found",
                       "trace_id": "<uuid>" } }
```

## 8. Conversion Rules

- All monetary values: legacy `Long` cents → target `Decimal` units, divide by 100, half-up.
- All timestamps: legacy epoch-ms → target ISO-8601 UTC.
- All identifiers: pass through. New IDs generated in target use UUID v7.
- All strings: trimmed; truncated to target field length with a logged warning.
- Unknown legacy enum value → target `OTHER` with a logged warning. Do not throw.
- `null` in legacy optional fields → omit the field in target (do not emit `null`).

## 9. Human Confirmation Items

- [ ] State semantics confirmed: `UNKNOWN → IN_PROGRESS + flag` is acceptable to product
- [ ] Decimal precision (`Decimal(18,2)`) covers all observed amounts
- [ ] `metadata` flat-map restriction does not break existing callers' use of `extJson`
- [ ] `Idempotency-Key` policy (max 64 chars) compatible with all callers
- [ ] Error-code rename does not break dashboards or alerting rules
- [ ] Truncation behavior (`note` to 500 chars) approved by product
- [ ] Tenant-id derivation rules approved by security
