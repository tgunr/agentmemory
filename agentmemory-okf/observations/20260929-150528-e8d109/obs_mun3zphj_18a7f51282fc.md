---
type: FileRead
title: Read Hermes session scratch log describing pending app.asar swap
description: /Users/davec/.hermes/cache/scratch/session-20260828.txt
resource: agentmemory://observation/obs_mun3zphj_18a7f51282fc
tags: ["app.asar swap", "Hermes desktop", "ConnectionSwitcher", "gateway switcher", "destructive deployment", "fileread"]
timestamp: 2026-09-29T20:08:27.073139+00:00
source: agentmemory
session_id: 20260929_150528_e8d109
importance: 6
confidence: 1
---
# Summary

Read a session scratch log showing that non-destructive edits to add a top-left gateway switcher in the Hermes desktop sidebar are complete and verified in the built bundle, but the destructive app.asar swap in /Applications/Hermes.app on mini.local is paused awaiting explicit user confirmation. The log also contrasts stable vs dev builds across pro.local and mini.local.

## Facts
- Session log documents a desktop-build change for Hermes app involving a destructive app.asar swap on mini.local
- Non-destructive source edits applied cleanly: gateway switcher pinned to top-left of session sidebar reusing ConnectionSwitcher + selectConnection machinery
- Bundle rebuilt successfully; change verified present in dist/assets/index-Ca0BvrmQ.js via classes pb-1.5 pt-0.5 and connection-switcher
- TypeScript check surfaced no errors in modified files; INEFFECTIVE_DYNAMIC_IMPORT warning is pre-existing and unrelated
- Destructive step pending explicit user go-ahead per hermes-desktop skill: quit Hermes PID 12229, back up app.asar to app.asar.bak-$(date +%s), copy new app.asar into /Applications/Hermes.app/Contents/Resources/, relaunch
- pro.local runs stable release v0.0.1 (repo 801 commits behind); mini.local runs rolling dev build at 73bd9b7 (1 commit behind)
- User clarify timed out; work is held at go-ahead gate and nothing destructive has touched the installed app

## Concepts
- app.asar swap
- Hermes desktop
- ConnectionSwitcher
- gateway switcher
- destructive deployment

## Files
- `/Users/davec/.hermes/cache/scratch/session-20260828.txt`
- `dist/assets/index-Ca0BvrmQ.js`
- `/Applications/Hermes.app/Contents/Resources/app.asar`

_Importance: 6 · Confidence: 1_
