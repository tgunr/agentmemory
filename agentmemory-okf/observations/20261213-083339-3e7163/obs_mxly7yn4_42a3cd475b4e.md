---
type: CommandRun
title: SSH log check reveals Hermes gateway profile lock conflict
description: Ran remote tail/grep on ~/.hermes/logs via SSH to davec@192.168.88.128
resource: agentmemory://observation/obs_mxly7yn4_42a3cd475b4e
tags: ["SSH remote log inspection", "Hermes gateway exclusive profile lock", "Electron app.asar stack traces", "commandrun"]
timestamp: 2026-12-13T14:38:15.328789+00:00
source: agentmemory
session_id: 20261213_083339_3e7163
importance: 5
confidence: 1
---
# Summary

A diagnostic SSH command was run against the remote macOS host to inspect Hermes desktop and GUI logs. The desktop.log revealed a gateway runtime conflict where the profile /Users/davec/.hermes is already owned by the gateway, causing session PATCH requests to fail with 409/503 errors. The logs explicitly advise draining and stopping the gateway before retrying.

## Facts
- SSH command to 192.168.88.128 as davec completed successfully (status ok, 672ms)
- desktop.log shows repeated 409 and 503 errors on PATCH /api/sessions/* endpoints
- Error detail: "Exclusive maintenance refused: Gateway runtime already owns profile /Users/davec/.hermes. Drain and stop the gateway, then retry."
- 503 errors include "owner_unavailable: starting" prefix for session local-d9aa9f5d...
- Stack traces reference Electron app.asar bundles under /Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/
- Suggested remediation from logs: drain and stop the gateway, then retry the session operation

## Concepts
- SSH remote log inspection
- Hermes gateway exclusive profile lock
- Electron app.asar stack traces

## Files
- `~/.hermes/logs/desktop.log`
- `~/.hermes/logs/gui.log`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/Resources/app.asar/dist/electron-chunk-chunk-BL6FU3AW.mjs`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/Resources/app.asar/dist/electron-chunk-main-THG4FHZ6.mjs`

_Importance: 5 · Confidence: 1_
