# ADR-002 - Battle Status History

## Status
Accepted for planned M-stage implementation. D07 has no business persistence model.

## Context
A battle uses `created`, `answering`, `ready`, `aborted`, `voted` and `scored`. Current status supports API decisions, while failures and legal transitions need basic traceability without full Event Sourcing.

## Alternatives
1. Store only `Battle.status`.
2. Store a complete event stream and replay current state.
3. Store `Battle.status` plus a `StatusEvent` for every legal transition.

## Rejected Options
- Reject current-status-only storage because it cannot explain how `aborted` or `scored` was reached.
- Reject full Event Sourcing because replay, snapshots and event versioning exceed D06 M scope.
- Reject events for illegal attempts because a rejected operation must not resemble an accepted transition.

## Decision
Store authoritative current status on `Battle` and append `StatusEvent` for each legal transition in the same transaction. Domain logic validates first. An illegal transition returns `409`, retains prior status and creates no event. Reasons use controlled values and never include credentials, private endpoints or raw Provider responses.

## Consequences
- Benefit: normal reads stay simple and legal history remains reviewable.
- Benefit: tests verify current state and event sequence.
- Cost: every legal transition adds a transactional write.
- Cost: prompt, timestamp and event retention details remain待确认.

## Rollback
If later evidence shows persisted events block the minimum implementation, retain `Battle.status` and temporarily use structured test logs. Mark this ADR superseded, record lost audit capability and preserve illegal-transition `409`; persisted history requires a later migration and ADR review.
