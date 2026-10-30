---
title: Make rate limits read from .env and keep them lenient
author: Michael
date: 2026-10-18
standing: true
---

## Decided
- Throttle limits are configured through `.env`, not hardcoded. The user has twice found the defaults too aggressive (blocked after 3-4 submits).
- Client apps send requests from one IP in dev, so a tight per-IP limit hits quickly.

## Watch out
- Signup was limited to 3 per hour per IP, which made smoke scripts need a server restart between runs.

_Told to Claude in 2 past sessions here, most recently on Oct 4._
