---
type: CommandRun
title: Failed patch: cold IPC passive-read support
description: Multi-file TypeScript patch attempted in the hermes-agent apps workspace; call exited 1 with truncated output.
resource: agentmemory://observation/obs_mxmad2wy_4a8c68fce923
tags: ["IPC error envelope", "passive cold read", "Electron host backend", "TypeScript discriminated union", "error predicate", "partial patch risk", "commandrun"]
timestamp: 2026-12-13T20:18:09.538318+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 7
confidence: 1
---
# Summary

A post-tool observation recorded a failed patch script that was meant to introduce a passive-cold IPC error path across shared and desktop Electron code. Because the call exited 1 and the captured output was truncated, it is unknown whether any files were modified and what exact error occurred. The patch should be treated as unverified until the files are checked.

## Facts
- The tool call ran a Python heredoc from ~/.hermes/hermes-agent/apps and returned status error with exit 1; no detailed stdout/stderr or diff was captured.
- The script intended to edit shared/src/cloud-signin-ipc.ts by adding a cold variant to HermesIpcResult<T>, adding ipcCold(message), treating cold like not-found in the throwing helper, and updating the header comment.
- It also intended to edit apps/desktop/electron/host-backend-singleton.ts by adding PassiveColdError with a passiveCold flag and an isPassiveColdError predicate (instance check, passiveCold flag, or message prefix 'Passive read:'), then throwing PassiveColdError for passive pool misses.
- It intended to edit apps/desktop/electron/cloud-auth-errors.ts to import ipcCold alongside ipcNotFound and ipcOk and map passive-cold errors to ipcCold; the captured script is truncated before the remaining replacements are visible.
- The Python script calls write_text after each file section, so a later failure could leave partial edits; the affected files should be inspected and diffed before rerunning.

## Concepts
- IPC error envelope
- passive cold read
- Electron host backend
- TypeScript discriminated union
- error predicate
- partial patch risk

## Files
- `shared/src/cloud-signin-ipc.ts`
- `apps/desktop/electron/host-backend-singleton.ts`
- `apps/desktop/electron/cloud-auth-errors.ts`

_Importance: 7 · Confidence: 1_
