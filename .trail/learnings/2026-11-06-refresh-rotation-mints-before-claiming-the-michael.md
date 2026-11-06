---
title: Refresh rotation mints before claiming the parent to beat revoke-all sweeps
author: Michael
date: 2026-11-06
branch: mbouclas/run-an-audit-test
cost: { minutes: 11, tokens: 65608 }
touches:
  - ".kiro/steering/trail.md"
  - scripts/smoke-refresh-grace.ts
  - src/auth/services/__tests__/token-expiration.spec.ts
  - src/auth/services/token.service.ts
---

## Decided
- rotateRefreshToken now mints the new access+refresh rows BEFORE the atomic claim of the parent row. A revoke-all sweep (logout-all, password reset, reuse detection) that lands before the claim either already revoked the minted rows or revokes the parent so the claim fails and we revoke our own mints. This is the only schema-free way to close the window; re-reading the parent after the mint is useless because our own claim already revoked it.
- replayReplacement re-reads the child row after re-minting an access token; if the child is revoked, the new access row is revoked and the replay returns null (401).
- Lost-race losers now mint two rows and immediately revoke them; token-expiration.spec.ts asserts that explicitly.
- token-expiration.spec.ts now file-disables no-unsafe-assignment alongside the other unsafe rules; the `.catch((e) => e)` pattern made it unfixable per test.

## Tried and ruled out
- Post-mint "re-check the parent revokedAt" for normal rotation: the sweep only touches revoked:false rows, so a parent we claimed carries no trace of the sweep.
- Prisma interactive transaction: no SELECT FOR UPDATE without raw SQL, and the sweep is a different request anyway.

## Watch out
- `docker compose --env-file /dev/null up -d postgres` builds a custom image with apt-get and takes well over 90 s; budget for it or point DATABASE_URL at an existing Postgres before running scripts/smoke-refresh-grace.ts.
