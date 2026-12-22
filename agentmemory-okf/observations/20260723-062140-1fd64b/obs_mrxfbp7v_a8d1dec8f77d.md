---
type: CommandRun
title: Queried local agent memory sessions API
description: curl to http://localhost:3113/agentmemory/sessions returned session metadata JSON
resource: agentmemory://observation/obs_mrxfbp7v_a8d1dec8f77d
tags: ["agent memory API", "session telemetry", "post_tool_call hooks", "React state management", "commandrun"]
timestamp: 2026-07-23T11:24:17.109450+00:00
source: agentmemory
session_id: 20260723_062140_1fd64b
importance: 4
confidence: 1
---
# Summary

Queried the local agent memory API to enumerate stored sessions. The response revealed several completed sessions with varying observation counts; most hermes-agent sessions lacked detailed tool data, while one agentmemory session contained 135 observations and a React component modification. This provides visibility into historical session telemetry and coding activity.

## Facts
- Command executed: curl -s "http://localhost:3113/agentmemory/sessions" | python3 filter
- Response contained multiple completed sessions across projects: /Users/davec/.hermes/hermes-agent, /Volumes/davec, /Users/davec/projects/UV/Love State, /Volumes/AI/agentmemory
- Session cb731076e754 had 4 observations but no actual tool execution data (empty post_tool_call hooks)
- Session 20260716_122629_af7dd2 had 135 observations and modified src/components/Button.jsx
- Concepts logged across sessions include system hooks, post_tool_call, React state management, Python environment discovery, Memory compression telemetry

## Concepts
- agent memory API
- session telemetry
- post_tool_call hooks
- React state management

## Files
- `src/components/Button.jsx`

_Importance: 4 · Confidence: 1_
