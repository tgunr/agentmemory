---
type: CommandRun
title: Checked macOS env and launchd plist for AgentMemory model config
description: PID 1893 env inspection and com.github.agentmemory.plist lookup
resource: agentmemory://observation/obs_mrtoqj1q_ce4361823180
tags: ["macOS launchd plist EnvironmentVariables", "qwen3-max model", "process environment variable inspection", "commandrun"]
timestamp: 2026-07-20T20:36:40.810747+00:00
source: agentmemory
session_id: 20260720_151652_9240be
importance: 5
confidence: 1
---
# Summary

Ran a terminal command to determine which model a summarize-type call uses on macOS. Inspected PID 1893's environment (no OPENAI_MODEL/AGENTMEMORY found), confirmed the AgentMemory launchd plist defines EnvironmentVariables, and correlated the ~21s health latency with qwen3-max from benchmark data.

## Facts
- macOS does not have /proc; used ps -p PID -o command to inspect process environment
- LaunchAgent plist at /Users/davec/Library/LaunchAgents/com.github.agentmemory.plist contains an EnvironmentVariables key
- No OPENAI_MODEL or AGENTMEMORY env vars were printed for PID 1893
- Health check reported ~21s; benchmark ties ~21s latency to the qwen3-max model

## Concepts
- macOS launchd plist EnvironmentVariables
- qwen3-max model
- process environment variable inspection

## Files
- `/Users/davec/Library/LaunchAgents/com.github.agentmemory.plist`

_Importance: 5 · Confidence: 1_
