---
type: Search
title: Inspect TUI gateway contract event payloads
description: Grepped types.py for TurnStatus and sed-read events.py payload sections via execute_code
resource: agentmemory://observation/obs_mun32qby_a20151f6a6d3
tags: ["TUI gateway contracts", "event payload schemas", "Python Payload base class", "WireEnum", "grep/sed file inspection", "search"]
timestamp: 2026-09-29T19:42:48.524843+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 2
confidence: 1
---
# Summary

The agent probed the TUI gateway contract definitions to locate a TurnStatus enum and the fields of MessageStart and MessageComplete payloads. The TurnStatus grep produced nothing, while the sed ranges surfaced session lifecycle and notification payloads instead, indicating those definitions live elsewhere or use different names.

## Facts
- grep for 'class TurnStatus' in /Users/davec/.hermes/hermes-agent/tui_gateway/contracts/types.py returned no output, so no TurnStatus class exists there.
- events.py lines 355-405 contain a session lifecycle section including ResumePhaseStatus (loading, complete, failed), SessionResumeProgressPayload (phase, status, message_count, message), SessionReclaimedPayload (session_id, stored_session_id, reason with idle_timeout | lru_evict | ws_orphan_reap), and SessionControlUpdatePayload wrapping SessionControlSnapshot with the session.control.update event.
- events.py lines 320-340 include a revision: int field and the NotificationShowPayload definition with fields text, level, kind, ttl_ms, key, and id.
- The script used Python subprocess.run to invoke grep and sed against the hermes-agent contract files and printed their stdout.

## Concepts
- TUI gateway contracts
- event payload schemas
- Python Payload base class
- WireEnum
- grep/sed file inspection

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/contracts/types.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/contracts/events.py`

_Importance: 2 · Confidence: 1_
