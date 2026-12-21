---
type: discovery
title: Export API returns session summaries; 57 sessions have real narrative summaries
description: Verified exported state structure via POST /agentmemory/export and inspect session summaries
resource: agentmemory://observation/obs_mtg0mgzw_c7fd03d5324e
tags: ["agentmemory export API", "session summary narrative", "keyDecisions", "observationCount ranking", "Bearer token auth", "macOS Tahoe Private API", "BlueBubbles iMessage gateway", "discovery"]
timestamp: 2026-08-30T16:20:05.127393+00:00
source: agentmemory
session_id: 20260830_110521_05cb8f
importance: 5
confidence: 1
---
# Summary

The agent exercised the agentmemory export endpoint and inspected the resulting JSON, confirming the export shape and that session objects carry rich summary fields (narrative, keyDecisions). It counted 57 sessions with genuine narrative summaries and sampled the three largest by observationCount to verify summary quality. This validates that session-level summaries are usable for reconstructing prior work.

## Facts
- POST http://127.0.0.1:3111/agentmemory/export with empty JSON body and Bearer auth returns top-level keys: bytes, observations, path, sessions, totalSessions
- Auth uses AGENTMEMORY_SECRET read from ~/.agentmemory/.env
- Export saved to /tmp/am-export.json; an existing /tmp/am-sessions.json was used for session analysis
- 57 sessions have a non-empty summary.narrative and a title not starting with "Empty"
- Top session by observation count: 20260718_064605_1b4835, project /Volumes/davec, 370 obs, title "Stabilized BlueBubbles–Hermes iMessage gateway on macOS Tahoe"
- BlueBubbles session decisions: keep SIP enabled with AppleScript fallback (Tahoe Private API needs SIP change), bind Hermes webhook to concrete LAN IPv4 since BlueBubbles may resolve localhost to IPv6
- Second: 20260717_030024_8711a9, project /Volumes/AI/agentmemory, 167 obs, title "Fix post_tool_call observation bug and document debugging pitfalls"
- Third: 20260716_122629_af7dd2, project /Volumes/AI/agentmemory, 135 obs, title "React Component Review and Python Environment Discovery"
- Session records expose id, project, startedAt, observationCount, summary.title, summary.narrative, summary.keyDecisions

## Concepts
- agentmemory export API
- session summary narrative
- keyDecisions
- observationCount ranking
- Bearer token auth
- macOS Tahoe Private API
- BlueBubbles iMessage gateway

## Files
- `/tmp/am-export.json`
- `/tmp/am-sessions.json`
- `~/.agentmemory/.env`
- `/Volumes/AI/agentmemory`
- `/Volumes/davec`

_Importance: 5 · Confidence: 1_
