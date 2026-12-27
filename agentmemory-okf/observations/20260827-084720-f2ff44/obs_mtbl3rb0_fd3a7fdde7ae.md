---
type: Search
title: Search platform connection patterns in gateway/run.py
description: Searched for .connect(, platform assignments, build/load/connect platform functions
resource: agentmemory://observation/obs_mtbl3rb0_fd3a7fdde7ae
tags: ["platform integration", "gateway runner", "messaging platform adapters", "platform configuration", "search"]
timestamp: 2026-08-27T13:54:33.077322+00:00
source: agentmemory
session_id: 20260827_084720_f2ff44
importance: 4
confidence: 1
---
# Summary

Searched run.py to understand how messaging platform integrations are connected and configured. Found 229 matches covering platform display overrides, gateway platform value resolution, home/thread env vars per platform, and notice rendering, though results were truncated and may need a narrower pattern or offset to view fully.

## Facts
- Searched /Users/davec/.hermes/hermes-agent/gateway/run.py
- Pattern: \.connect\(|platforms\b.*=|build_platform|load_platform|connect_platforms|for .*platform
- Total match count: 229; results truncated
- Matches found across lines 1-882, 1026-1060, and 2020-2041
- Module provides start_gateway() and GatewayRunner class for messaging platform integrations
- Identified functions: render_notice_line, _gateway_platform_value, _home_target_env_var, _home_thread_env_var
- Platform config accessed via user_config["display"]["platforms"][platform_key]

## Concepts
- platform integration
- gateway runner
- messaging platform adapters
- platform configuration

## Files
- `/Users/davec/.hermes/hermes-agent/gateway/run.py`

_Importance: 4 · Confidence: 1_
