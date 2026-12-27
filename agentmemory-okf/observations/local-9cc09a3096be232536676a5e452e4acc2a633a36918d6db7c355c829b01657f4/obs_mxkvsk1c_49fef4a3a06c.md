---
type: CommandRun
title: Browser JS resource timing check returned no matching entries
description: Checked performance resource timings for 'allpage' or 'search' requests
resource: agentmemory://observation/obs_mxkvsk1c_49fef4a3a06c
tags: ["performance API", "resource timing", "browser automation", "commandrun"]
timestamp: 2026-12-12T20:42:31.152890+00:00
source: agentmemory
session_id: local-9cc09a3096be232536676a5e452e4acc2a633a36918d6db7c355c829b01657f4
importance: 3
confidence: 1
---
# Summary

A browser JavaScript execution queried the Performance API for resource timing entries whose URLs contain 'allpage' or 'search'. The filtered output was empty, indicating no such requests had been recorded in the page's resource timing buffer at that point.

## Facts
- browser_exec ran JavaScript querying performance.getEntriesByType('resource')
- Filter matched URLs containing 'allpage' or 'search'
- Result was empty (no matching resource timing entries)
- Execution succeeded with exit code 0 in 275ms

## Concepts
- performance API
- resource timing
- browser automation

_Importance: 3 · Confidence: 1_
