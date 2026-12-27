---
type: CommandRun
title: Inspected Hermes Desktop state on mini.local
description: Checked running processes, app bundle, connection config timestamps, and switcher gating code
resource: agentmemory://observation/obs_mtd4b6j7_e8f98d7080da
tags: ["Hermes Desktop", "Electron app bundle", "Hermes connection configuration", "connection switcher gating", "process inspection with ps", "commandrun"]
timestamp: 2026-08-28T15:39:58.288900+00:00
source: agentmemory
session_id: 20260828_103628_84228a
importance: 4
confidence: 1
---
# Summary

A diagnostic check on mini.local looked for a running Hermes Desktop/Electron process, verified the macOS app bundle, compared timestamps of the two Hermes connection configuration files, and inspected the desktop connection switcher source. The results show the app bundle is present and connections.json is much newer than connection.json, while the only visible switcher condition involves a one-connection threshold.

## Facts
- Process inspection on mini.local returned ten Python processes with PIDs 55515, 55516, 55535, 55536, 55537, 55538, 55539, 55542, 55575, and 55577, all with comm /Users/davec/.hermes/hermes-agent/.venv/bin/python; no separate Electron or Hermes.app GUI process was shown.
- /Applications/Hermes.app exists in /Applications.
- /Users/davec/Library/Application Support/Hermes/connections.json had mtime 2026-08-28 10:39, while /Users/davec/Library/Application Support/Hermes/connection.json had mtime 2026-07-07 12:22.
- Source grep for mode.*local, connections.length <= 1, or <= 1 in connection-switcher.tsx returned only line 123: if (connections.length <= 1) {, within the head-limited output.
- The terminal command exited with code 0 and no error output.

## Concepts
- Hermes Desktop
- Electron app bundle
- Hermes connection configuration
- connection switcher gating
- process inspection with ps

## Files
- `/Applications/Hermes.app`
- `/Users/davec/Library/Application Support/Hermes/connections.json`
- `/Users/davec/Library/Application Support/Hermes/connection.json`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/connection-switcher.tsx`

_Importance: 4 · Confidence: 1_
