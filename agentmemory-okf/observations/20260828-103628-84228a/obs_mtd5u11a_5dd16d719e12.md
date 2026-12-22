---
type: CommandRun
title: Hermes app.asar swap aborted: process still running
description: Update script killed PID 12229 but Hermes remained active, aborting before any file changes
resource: agentmemory://observation/obs_mtd5u11a_5dd16d719e12
tags: ["macOS app update", "app.asar replacement", "process termination and verification", "codesign ad-hoc Gatekeeper", "commandrun"]
timestamp: 2026-08-28T16:22:37.241822+00:00
source: agentmemory
session_id: 20260828_103628_84228a
importance: 5
confidence: 1
---
# Summary

A deployment script attempted to update Hermes.app by replacing its app.asar bundle. It first tried to terminate the running instance (PID 12229), but after issuing kill and waiting two seconds, pgrep confirmed the process was still alive, so the script aborted before touching any files. The update is pending until Hermes fully exits.

## Facts
- Target app: /Applications/Hermes.app
- Attempted to kill Hermes PID 12229, wait 2s, then verify process exit via pgrep
- Process was still running after kill+sleep; script printed "STILL RUNNING, abort" and exited at step 1
- No backup, asar swap, codesign, or quarantine clearing occurred because of the early abort
- Planned steps included: cp old asar to .bak-timestamp, cp new asar from ~/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/Resources/app.asar, ad-hoc codesign --force --deep --sign -, xattr -dr com.apple.quarantine
- Command exit_code: 0

## Concepts
- macOS app update
- app.asar replacement
- process termination and verification
- codesign ad-hoc Gatekeeper

## Files
- `/Applications/Hermes.app`
- `$HOME/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/Resources/app.asar`

_Importance: 5 · Confidence: 1_
