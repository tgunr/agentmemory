---
type: discovery
title: Session Start Hook Observed
description: Identification of project runtime path via SessionStart hook
resource: agentmemory://observation/obs_mvcnd1xm_1c298fc14cb3
tags: ["SessionStart hook", "plugin runtime environment", "Kilo Desktop", "discovery"]
timestamp: 2026-10-17T17:04:56.840Z
source: agentmemory
session_id: evt_14ad2e1e60013qCc3xRcACxJW0
importance: 3
confidence: 1
---
# Summary

The system triggered a SessionStart hook, revealing the absolute filesystem path for the Kilo Desktop plugin runtime. This provides the necessary context for locating plugin-specific assets and server configurations.

## Facts
- Hook name: SessionStart
- Event type: session.updated
- Project runtime directory: /Users/davec/Library/Application Support/Kilo Desktop/plugins/kilo-server/runtime

## Concepts
- SessionStart hook
- plugin runtime environment
- Kilo Desktop

## Files
- `/Users/davec/Library/Application Support/Kilo Desktop/plugins/kilo-server/runtime`

_Importance: 3 · Confidence: 1_
