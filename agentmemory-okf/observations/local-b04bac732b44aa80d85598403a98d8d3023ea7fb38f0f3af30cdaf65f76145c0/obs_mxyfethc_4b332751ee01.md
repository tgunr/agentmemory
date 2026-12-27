---
type: FileRead
title: Read restart_when_idle.py (offset 100)
description: Gateway idle-restart helper functions
resource: agentmemory://observation/obs_mxyfethc_4b332751ee01
tags: ["graceful restart", "idle detection", "ingress adapter settle", "session authority", "fileread"]
timestamp: 2026-12-22T08:12:42.816383+00:00
source: agentmemory
session_id: local-b04bac732b44aa80d85598403a98d8d3023ea7fb38f0f3af30cdaf65f76145c0
importance: 3
confidence: 1
---
# Summary

Inspected the middle section of restart_when_idle.py, covering idle detection, ingress adapter discovery/recovery, admitted turn keys, dispatch busy checks, and adapter settle racing. These functions coordinate graceful restarts without dropping in-flight or pending platform work.

## Facts
- File: /home/davec/.hermes/hermes-agent/gateway/restart_when_idle.py
- Read with offset=100, limit=145; content truncated mid-function
- _idle(runner) returns true when awaitable work count <= 0 and no background units
- _restart_ingress_adapters collects adapters implementing settle_inbound_for_restart
- _ingress_recovering treats only in-flight adapter connects (not queued retries) as blocking restart
- _admitted_turn_keys unions runner._running_agents with executing sessions from all authorities
- _adapter_dispatch_busy checks base-platform active/pending sessions outside admitted turns
- _settle_unless_forced races one adapter's settle against a force cancellation

## Concepts
- graceful restart
- idle detection
- ingress adapter settle
- session authority

## Files
- `/home/davec/.hermes/hermes-agent/gateway/restart_when_idle.py`

_Importance: 3 · Confidence: 1_
