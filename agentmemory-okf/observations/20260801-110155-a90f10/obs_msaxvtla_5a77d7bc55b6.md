---
type: Error
title: Memory replace failed - missing content field
description: Attempt to update Hermes profile list in memory
resource: agentmemory://observation/obs_msaxvtla_5a77d7bc55b6
tags: ["memory tool", "Hermes profiles", "parameter validation", "error"]
timestamp: 2026-08-01T22:24:49.285108+00:00
source: agentmemory
session_id: 20260801_110155_a90f10
importance: 3
confidence: 1
---
# Summary

An attempt to update the Hermes profile information in memory failed because the replace action used incorrect parameter names (old_text/new_string instead of content). The intended change was to remove a non-existent "cnc" profile from the list and clarify that only 9 profiles exist on disk under ~/.hermes/profiles/.

## Facts
- Memory tool replace action failed with error: "content is required for 'replace' action.", success: false
- Input used "old_text" and "new_string" but API requires "content" field
- Old text incorrectly listed 10 Hermes profiles including "cnc"
- New text corrects to 9 profiles and explicitly states no `cnc` profile exists
- 9 valid profiles: ai, cc, default, develop, ollama, personal, pveroot, ranch, shop

## Concepts
- memory tool
- Hermes profiles
- parameter validation

## Files
- `~/.hermes/profiles/`

_Importance: 3 · Confidence: 1_
