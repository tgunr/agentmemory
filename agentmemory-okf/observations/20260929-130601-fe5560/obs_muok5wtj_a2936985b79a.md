---
type: CommandRun
title: bind_module install sites and event payload classes discovered
description: Searched tui_gateway repo for bind_module usage and StreamDeltaPayload/MessageDeltaPayload class definitions
resource: agentmemory://observation/obs_muok5wtj_a2936985b79a
tags: ["Python module binding / bind_module", "event payload classes", "codebase grep search", "commandrun"]
timestamp: 2026-09-30T20:28:56.549649+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 5
confidence: 1
---
# Summary

A Python script used subprocess to grep the tui_gateway codebase for bind_module installation sites and event payload class definitions. The results show a consistent pattern of bind_module(globals(), server, skip=("_",)) across most method modules, with a few exceptions that omit the skip argument. The StreamDeltaPayload search output was truncated, so class field details were not fully captured.

## Facts
- Root path: /Users/davec/.hermes/hermes-agent/tui_gateway/
- 30+ Python files contain bind_module(globals(), server, skip=("_",)) calls
- Files calling bind_module without skip parameter: methods_profiles.py:724, methods_session_foreign.py:46, methods_subagents.py:132
- Sample files with skip pattern: agent_callbacks.py:603, billing_view.py:201, change_watcher.py:356, compute_host_bridge.py:357, methods_browser.py:175
- Command output was truncated before StreamDeltaPayload/MessageDeltaPayload class details could be fully captured
- Searched contracts/events.py for class StreamDeltaPayload and class MessageDeltaPayload with 14 lines of context

## Concepts
- Python module binding / bind_module
- event payload classes
- codebase grep search

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/agent_callbacks.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_profiles.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_session_foreign.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_subagents.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/contracts/events.py`

_Importance: 5 · Confidence: 1_
