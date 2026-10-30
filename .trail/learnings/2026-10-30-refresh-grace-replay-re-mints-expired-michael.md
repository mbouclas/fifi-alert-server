---
title: Refresh-grace replay re-mints expired access tokens; audit findings triage
author: Michael
date: 2026-10-30
branch: main
cost: { minutes: 17, tokens: 242478 }
touches:
  - ".github/copilot-instructions.md"
  - ".kiro/settings/mcp.json"
  - ".kiro/steering/graft.md"
  - AGENTS.md
  - docs/BEARER_TOKEN_SETUP.md
  - new-worktree.ps1
  - opencode.json
  - scripts/smoke-refresh-grace.ts
  - src/auth/services/__tests__/token-expiration.spec.ts
  - src/auth/services/token.service.ts
---

## Decided
- In-grace refresh replay (TokenService.replayReplacement) re-mints the access token when the stored one has expired, keeping the same refresh token. The refresh token is the contract; the access token is not.
- Smoke scripts compare refresh tokens on replay, not whole response bodies.
- Smoke scripts use try/finally for user cleanup (pattern in scripts/smoke-refresh-race.ts).
- Audit findings about fixed smoke passwords and about testing the exact 300 s grace boundary live were rejected: signup is public and the account is throwaway; the boundary is covered by token-expiration.spec.ts with mocked time.

## Tried and ruled out
- Returning 401 on replay when the access token expired: would log out a client that lost the rotation response, defeating the grace window.
- A 5-minute live boundary smoke: slow, and the script cannot know the server's configured grace.

## Watch out
- `docker compose up` fails here because .env line 1 has a key with a space; use `--env-file /dev/null` or start postgres another way.
- Local DATABASE_URL expects postgres on localhost:5432 from docker-compose.yml service `postgres`; other containers also sit on 5432 without host mapping.
- `prisma db execute --stdin` needs raw table names (`"user"` is `users`? no: the model maps elsewhere); count rows with a tiny Prisma script instead.
- gitnexus detect_changes reports neighbouring methods as touched when the index is stale; trust the diff.
