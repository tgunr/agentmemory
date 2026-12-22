---
type: CommandRun
title: Electron ASAR asset mismatch detected
description: Verified app.asar contents against local dist build in Hermes desktop app
resource: agentmemory://observation/obs_mv2qem0o_4adacf86fa4a
tags: ["Electron ASAR", "asset hashing / cache busting", "app packaging verification", "commandrun"]
timestamp: 2026-10-10T18:32:26.613362+00:00
source: agentmemory
session_id: 20261010_125129_b40f5d
importance: 6
confidence: 1
---
# Summary

A verification command compared the packaged Electron app.asar against the local dist build and found a mismatch: the ASAR holds stale hashed asset chunks while dist/index.html points to newer chunks (index-D8LKecIp.js, i18n-6BHTp9SH.js) that are absent from the archive. The app bundle must be rebuilt/repackaged so the ASAR matches the current build output.

## Facts
- Command ran in /Users/davec/.hermes/hermes-agent/apps/desktop against release/mac-arm64/Hermes.app/Contents/Resources/app.asar
- ASAR contains old asset chunks: i18n-BcQqUASK.js, index-C4VYjzSi.js, index-DHtYck30.css, index.html
- Local dist/index.html references new chunks: i18n-6BHTp9SH.js, index-D8LKecIp.js
- ASAR does not contain the new chunks index-D8LKecIp.js or i18n-6BHTp9SH.js
- Exit code 0, no error; mismatch confirmed by empty third grep

## Concepts
- Electron ASAR
- asset hashing / cache busting
- app packaging verification

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/Resources/app.asar`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/dist/index.html`

_Importance: 6 · Confidence: 1_
