---
type: Observation
title: post_tool_call
description: 
resource: agentmemory://observation/obs_mxyfc3oz_705b89a043ed
tags: ["observation"]
timestamp: 2026-12-22T08:10:36.083022+00:00
source: agentmemory
session_id: local-b04bac732b44aa80d85598403a98d8d3023ea7fb38f0f3af30cdaf65f76145c0
importance: 5
confidence: 0.3
---
# Summary

{"duration_ms":2635,"error_message":null,"is_error":false,"status":"ok","task_id":"local-b04bac732b44aa80d85598403a98d8d3023ea7fb38f0f3af30cdaf65f76145c0","tool_call_id":"call_8e20521f27b1be35df3c7fab","tool_input":{"command":"hermes config get agent 2>&1 | grep -iE 'restart|drain|timeout' ; echo ---; grep -n \"restart_after_turn_timeout\\|restart_drain_timeout\\|cron_drain_timeout\" ~/.hermes/co…

_Importance: 5 · Confidence: 0.3_
