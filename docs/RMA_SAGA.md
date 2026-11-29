# Returns / RMA Saga

> Back to [README](../README.md). Related: [SAGA_PATTERNS.md](SAGA_PATTERNS.md).

The RMA (Return Merchandise Authorization) saga lives in `order-service`
(`saga/rma/`) and mirrors the `RefundOrchestrator` pattern. Unlike a refund it
has a real-world pause — between `AWAITING_SHIPMENT` and `RECEIVED` the customer
physically ships the parcel back — so it is split into three operator-driven
checkpoints: `requestReturn`, `markReceived`, `inspect`.

- `inspect(APPROVED)` delegates refund + inventory restoration to the existing
  `RefundOrchestrator` (`refundOrchestrator.startRefund(orderId, "RMA-" + rmaNumber, userEmail)`).
  The returned `RefundSagaState` maps COMPLETED → `ReturnStatus.COMPLETED`,
  FAILED/COMPENSATED → `ReturnStatus.FAILED`.
- `inspect(REJECTED)` ships the parcel back via `MockShippingClient` and
  publishes `rma.rejected`.
- `RmaRecoveryScheduler` re-drives returns stuck in transient states.

## Components

**order-service** (`saga/rma/`)
- `Return` (JPA entity) with `ReturnLine` children for line-level returns, `ReturnStatus` (lifecycle enum), repositories
- `RmaOrchestrator` — main service
- `RmaRecoveryScheduler` — re-drives stuck transient states
- `RmaController` — REST endpoints
- `RmaEventPublisher` / `RmaEvent` — Kafka events
- `MockShippingClient` — fake carrier integration (stable interface for a real FedEx/DHL/UPS SDK)
- Schema: `db/migration/V6__Create_returns_table.sql`, line-level returns + restocking fee in `V8__Create_return_lines_and_restocking_fee.sql`

**notification-service**
- `kafka/RmaEventConsumer` — listeners for requested / completed / rejected
- Templates `rma-requested.html`, `rma-completed.html`, `rma-rejected.html`

## Known limitations

- Shipping is mocked (`MockShippingClient`).
- Recovery-state list is not configurable (e.g. auto-cancel `AWAITING_SHIPMENT` after 30 days).
