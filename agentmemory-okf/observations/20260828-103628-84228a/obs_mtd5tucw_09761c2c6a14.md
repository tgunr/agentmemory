---
type: CommandRun
title: Checked running Hermes desktop and asar paths
description: Verified installed and newly built app asars match
resource: agentmemory://observation/obs_mtd5tucw_09761c2c6a14
tags: ["Electron app packaging", "asar deployment", "commandrun"]
timestamp: 2026-08-28T16:22:28.588323+00:00
source: agentmemory
session_id: 20260828_103628_84228a
importance: 4
confidence: 1
---
# Summary

The command confirmed one Hermes desktop process is currently running and compared the installed and newly built app.asar files. Both asar files have identical size and timestamp, indicating the build output matches the installed application resources.

## Facts
- Hermes desktop is running as PID 12229 from /Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/MacOS/Hermes.
- /Applications/Hermes.app/Contents/Resources/app.asar exists and is 8,824,431 bytes, modified Aug 28 11:21.
- The newly built app.asar at /Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/Resources/app.asar also is 8,824,431 bytes, modified Aug 28 11:21.

## Concepts
- Electron app packaging
- asar deployment

## Files
- `/Applications/Hermes.app/Contents/Resources/app.asar`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/Resources/app.asar`

_Importance: 4 · Confidence: 1_
