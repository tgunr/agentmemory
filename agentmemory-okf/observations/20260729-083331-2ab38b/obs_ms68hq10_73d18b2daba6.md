---
type: Search
title: Search for "timezone" usage in bluebubbles.py
description: Found 3 references, all using datetime.now(timezone.utc)
resource: agentmemory://observation/obs_ms68hq10_73d18b2daba6
tags: ["timezone", "datetime UTC timestamp", "search"]
timestamp: 2026-07-29T15:22:56.383887+00:00
source: agentmemory
session_id: 20260729_083331_2ab38b
importance: 2
confidence: 1
---
# Summary

A grep search for "timezone" in bluebubbles.py returned 3 matches, all using datetime.now(timezone.utc).timestamp() for timestamp generation. No timezone configuration or conversion logic beyond UTC was found.

## Facts
- Line 595: self._sent_guids[str(msg_id)] = datetime.now(timezone.utc).timestamp()
- Line 606: _ts = datetime.now(timezone.utc).timestamp()
- Line 1113: _now = record.get("__now__") or datetime.now(timezone.utc).timestamp()
- File: ~/.hermes/hermes-agent/gateway/platforms/bluebubbles.py

## Concepts
- timezone
- datetime UTC timestamp

## Files
- `~/.hermes/hermes-agent/gateway/platforms/bluebubbles.py`

_Importance: 2 · Confidence: 1_
