---
type: Search
title: Git conflict markers found across repository
description: Search for lines beginning with 7 or more conflict-marker characters
resource: agentmemory://observation/obs_mto4jusj_c468c38422e8
tags: ["git merge conflicts", "conflict markers", "repository hygiene", "search"]
timestamp: 2026-09-05T08:32:10.910306+00:00
source: agentmemory
session_id: 20260905_033035_3be267
importance: 8
confidence: 1
---
# Summary

The search found unresolved Git conflict markers in several core source files, indicating incomplete merge resolution. These conflicts span large sections of code and should be resolved before further development or release. Other matches are horizontal-rule or test separator lines and are not merge conflicts.

## Facts
- 51 total matches found under /Users/davec/.hermes/hermes-agent
- Unresolved merge conflict markers appear in tools/send_message_tool.py (lines 577, 2828, 2843)
- Unresolved merge conflict markers appear in cli.py (lines 3255, 3460, 3462)
- Unresolved merge conflict markers appear in tui_gateway/methods_tools.py (lines 17, 49, 237, 853, 1585, 1592)
- Unresolved merge conflict markers appear in gateway/platforms/bluebubbles.py (lines 118, 144, 149, 256, 286, 298, 407, 420, 423, 450, 463, 467, 484, 503, 514)
- Unresolved merge conflict markers appear in gateway/run.py (lines 3927, 6895, 6896)
- Unresolved merge conflict markers appear in tools/environments/local.py (lines 315, 343, 345)
- Remaining matches are documentation/test separator lines, not Git conflict markers

## Concepts
- git merge conflicts
- conflict markers
- repository hygiene

## Files
- `tools/send_message_tool.py`
- `cli.py`
- `tui_gateway/methods_tools.py`
- `gateway/platforms/bluebubbles.py`
- `gateway/run.py`
- `tools/environments/local.py`

_Importance: 8 · Confidence: 1_
