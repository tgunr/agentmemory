---
type: CommandRun
title: GW-DIAG search in Hermes desktop asar assets
description: Verified GW-DIAG presence in local dist and release/installed app.asar
resource: agentmemory://observation/obs_mtd8chvq_6df96dc6aa80
tags: ["asar archive inspection", "GW-DIAG diagnostic marker", "electron app.asar verification", "commandrun"]
timestamp: 2026-08-28T17:32:58.115845+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 5
confidence: 1
---
# Summary

Searched the Hermes desktop build for the GW-DIAG marker across all bundled JS assets; none of the local dist/assets files contain it. The command also prepared to compare the release asar with the installed asar via inode and extract the installed asar to confirm GW-DIAG presence, but output was truncated before those results appeared.

## Facts
- Command ran from /Users/davec/.hermes/hermes-agent/apps/desktop
- grep -c "GW-DIAG" on all dist/assets/*.js files returned 0 for every file
- Checked release asar at release/mac-arm64/Hermes.app/Contents/Resources/app.asar
- Checked installed asar at /Applications/Hermes.app/Contents/Resources/app.asar
- Attempted asar extract of installed app.asar to /tmp/hb-verify for verification
- Output was truncated; full extraction/inode comparison results not visible

## Concepts
- asar archive inspection
- GW-DIAG diagnostic marker
- electron app.asar verification

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/dist/assets/*.js`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/Resources/app.asar`
- `/Applications/Hermes.app/Contents/Resources/app.asar`
- `/tmp/hb-verify/dist/assets/*.js`

_Importance: 5 · Confidence: 1_
