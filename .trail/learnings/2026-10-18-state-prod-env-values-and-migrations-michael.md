---
title: State prod .env values and migrations needed per change
author: Michael
date: 2026-10-18
standing: true
touches:
  - deploy.sh
---

## Decided
- When a change adds an env var or a Prisma migration, say which variable goes in the production `.env`, with the concrete value, and that a migration is needed.
- `deploy.sh` should run `bunx prisma migrate deploy` right after `bun install`, so migrations don't get skipped on deploy.
- Env vars for the API live in this repo's `.env`, not the frontend's. Also give dev values.

_Told to Claude in 3 past sessions here, most recently on Oct 17._
