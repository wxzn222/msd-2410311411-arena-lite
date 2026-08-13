# ADR-001 - ELO Settlement Timing

## Status
Accepted for planned M-stage implementation. D07 has no business settlement code.

## Context
PRD/SPEC require one valid vote, identity reveal, deterministic ELO updates, repeat-settlement protection and observable errors. The rating update point must be centralized and testable.

## Alternatives
1. Update ELO inside `POST /battles/{id}/vote`.
2. Automatically settle when `vote_count >= required_votes`.
3. Require admin `POST /battles/{id}/settle` after `voted`.

## Rejected Options
- Reject vote-time update because vote persistence, reveal and two rating updates would complicate idempotency.
- Reject background automatic settlement because hidden timing reduces reproducibility and D06 does not require workers.

## Decision
Use admin `POST /battles/{id}/settle` as the single ELO update entry. It is valid only from `voted`; calculate both ratings, apply half-up rounding and score floor, persist both ratings and `scored` in one transaction, then reveal identities. Repeated, early, or `aborted` settlement returns `409` without changes.

## Consequences
- Benefit: ELO mutation, reveal and idempotency have one auditable boundary.
- Benefit: tests assert 1500 versus 1500 gives 1516 and 1484.
- Cost: leaderboard changes require a separate authorized request and an atomic transaction across both ratings, battle and `StatusEvent`.

## Rollback
If later evidence shows explicit settlement blocks the required flow, mark this ADR superseded and record evidence. The fallback is synchronous settlement inside voting while preserving the ELO function, transaction boundary and duplicate protection; review PRD/SPEC before changing the public contract.
