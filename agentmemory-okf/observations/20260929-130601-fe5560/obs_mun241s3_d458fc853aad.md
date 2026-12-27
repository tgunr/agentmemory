---
type: Search
title: Locate bind_transport import and guard callback wiring
description: Exploration of tui_gateway/server.py and tools/terminal_tool.py
resource: agentmemory://observation/obs_mun241s3_d458fc853aad
tags: ["bind_transport", "approval callback", "terminal tool guards", "search"]
timestamp: 2026-09-29T19:15:50.399841+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 3
confidence: 1
---
# Summary

Explored where bind_transport is imported in the TUI gateway server and how terminal approval guards obtain their callback. The server re-exports bind_transport from transport; terminal guards route approval prompts through _get_approval_callback.

## Facts
- tui_gateway/server.py line 45 imports bind_transport (alongside FanoutTransport, StdioTransport, Transport) from tui_gateway.transport
- tui_gateway/server.py line 48 defines logger = logging.getLogger(__name__)
- tools/terminal_tool.py _check_all_guards delegates to _check_all_guards_impl, passing approval_callback=_get_approval_callback() and has_host_access

## Concepts
- bind_transport
- approval callback
- terminal tool guards

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/server.py`
- `/Users/davec/.hermes/hermes-agent/tools/terminal_tool.py`

_Importance: 3 · Confidence: 1_
