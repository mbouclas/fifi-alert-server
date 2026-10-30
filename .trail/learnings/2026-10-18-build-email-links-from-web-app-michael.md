---
title: "Build email links from WEB_APP_URL, not the API host"
author: Michael
date: 2026-10-18
standing: true
---

## Decided
- Every link in an email (verify, alert, sighting) uses the `.env` `WEB_APP_URL` as its host. This server is the API, so links must point at the web app.
- Alert link is `${WEB_APP_URL}/alerts/:id`. Sighting link is `${WEB_APP_URL}/alerts/:id/sighting`.

## Watch out
- When adding a new email or template, check every URL. Better-auth defaults to the API origin.

_Told to Claude in 2 past sessions here, most recently on Sep 27._
