---
type: FileRead
title: Read workspace context documentation
description: Reviewing roster and section architecture
resource: agentmemory://observation/obs_mxmwxtya_35a3ed50ec33
tags: ["agent architecture", "state management", "roster organization", "gateway connections", "fileread"]
timestamp: 2026-12-14T06:50:09.250663+00:00
source: agentmemory
session_id: 20261213_230953_60fd68
importance: 5
confidence: 1
---
# Summary

The agent retrieved the 'references/roster-and-sections.md' file to understand the architectural distinction between bots, sections, group chats, and gateway connections. This clarifies how state is managed and how the UI organizes agent visibility.

## Facts
- Bots are workers consisting of model, skills, memory, and sessions.
- Bot state is stored in ~/.hermes/profiles/<name>/ (config.yaml, SOUL.md, state.db).
- Sections are headings in the roster, not filesystem folders; membership is defined in profile.yaml ui_meta.
- A bot belongs to exactly one section; there is no tagging system.
- Gateway connections are defined in ~/.hermes/gateway-connections.json.
- Sections compose with connection buckets; connection headings remain top-level.

## Concepts
- agent architecture
- state management
- roster organization
- gateway connections

## Files
- `references/roster-and-sections.md`

_Importance: 5 · Confidence: 1_
