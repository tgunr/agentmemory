---
type: CommandRun
title: Searched idle_ttl config and gateway logs
description: post_tool_call hook output from terminal search
resource: agentmemory://observation/obs_mxub5la8_d0e1821ca47e
tags: ["idle TTL configuration", "agent cache pressure", "gateway API server logs", "commandrun"]
timestamp: 2026-12-19T11:02:29.120891+00:00
source: agentmemory
session_id: local-28c6b1b8986589d37fe7b6ed9f15b37253a6686b4d97fa862c3d33682612933d
importance: 5
confidence: 1
---
# Summary

A terminal command searched for idle TTL configuration across gateway Python files and checked gateway logs for API server activity. The search revealed idle_ttl_secs configuration in agent_cache_pressure.py and the _agent_cache_idle_ttl method in run_agent_cache.py, along with historical API server connection/disconnection log entries. This matters for understanding agent cache idle timeout behavior and gateway connectivity history.

## Facts
- Command searched gateway/*.py and gateway/platforms/*.py for IDLE_TTL|idle_ttl patterns
- Found idle_ttl_secs defined in gateway/agent_cache_pressure.py at lines 34, 38, and 135
- Found _agent_cache_idle_ttl method in gateway/run_agent_cache.py at lines 1015-1018
- run_agent_cache.py references idle_ttl at lines 1154 and 1163 for activity comparison
- gateway.log shows api_server connected at 2026-07-02 15:42:16 and disconnected at 16:24:08
- Log directory contains tui_gateway_crash.log, update.log, and update_receipts directory
- Command exit code was 0, no errors

## Concepts
- idle TTL configuration
- agent cache pressure
- gateway API server logs

## Files
- `gateway/agent_cache_pressure.py`
- `gateway/run_agent_cache.py`
- `~/.hermes/logs/gateway.log`

_Importance: 5 · Confidence: 1_
