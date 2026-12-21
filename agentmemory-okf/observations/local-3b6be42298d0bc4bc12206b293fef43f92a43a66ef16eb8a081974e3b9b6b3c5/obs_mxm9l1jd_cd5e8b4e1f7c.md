---
type: CommandRun
title: Read backend readiness and startup timeout logic
description: Terminal read of electron/backend-ready.ts in the desktop app directory
resource: agentmemory://observation/obs_mxm9l1jd_cd5e8b4e1f7c
tags: ["backend readiness detection", "spawn timeout", "merged stdout and stderr", "source update repair", "desktop Electron backend", "uvicorn", "vitest fake timers", "commandrun"]
timestamp: 2026-12-13T19:56:21.385569+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 7
confidence: 1
---
# Summary

A terminal command read the first 120 lines of electron/backend-ready.ts to understand desktop backend readiness detection and startup timeout behavior. The file defines sentinel matching for merged output, a 90000 ms default with a 45000 ms floor, and source-update banner grace and cap logic intended to avoid killing healthy or repairing backends and orphaning processes. The output was truncated before the full environment override resolver was visible.

## Facts
- electron/backend-ready.ts defines readiness matching for desktop backend startup, accepting either HERMES_BACKEND_READY or HERMES_DASHBOARD_READY with a port number.
- READY_IN_MERGED_OUTPUT_RE matches the sentinel on a token boundary so it works when uvicorn stderr chunks lack a trailing newline and the sentinel is spliced onto prior output; this addresses issue #103792.
- Default port announce timeout is 90000 ms with a minimum floor of 45000 ms; HERMES_DESKTOP_PORT_ANNOUNCE_TIMEOUT_MS can extend it but is clamped to the floor to avoid bad values causing boot flakiness.
- The larger default prevents cold-start import and Defender scanning delays from killing a healthy backend and respawning it into orphaned processes, referencing issue #50209.
- Source-completion banners matching finishing an interrupted source update or completing source-update dependencies rearm the deadline with a 5-minute grace per banner and a 30-minute total cap; venv_sync repair tails can take 19-22 minutes per issue #122206, so killing and respawning would restart repairs.
- The source-completion grace uses the real clock via process.hrtime.bigint() divided by 1_000_000n because vitest fake timers advancing Date.now() would otherwise keep the cap from firing.
- Tool output was truncated after the start of resolvePortAnnounceTimeoutMs.

## Concepts
- backend readiness detection
- spawn timeout
- merged stdout and stderr
- source update repair
- desktop Electron backend
- uvicorn
- vitest fake timers

## Files
- `~/.hermes/hermes-agent/apps/desktop/electron/backend-ready.ts`

_Importance: 7 · Confidence: 1_
