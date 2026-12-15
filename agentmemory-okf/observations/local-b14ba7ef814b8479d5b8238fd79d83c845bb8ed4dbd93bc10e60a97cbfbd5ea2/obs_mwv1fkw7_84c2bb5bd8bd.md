---
type: CommandRun
title: Query AgentMemory session distribution
description: Analyzing session density across different project paths
resource: agentmemory://observation/obs_mwv1fkw7_84c2bb5bd8bd
tags: ["agent memory replay", "session telemetry", "data aggregation", "commandrun"]
timestamp: 2026-11-24T18:38:22.855352+00:00
source: agentmemory
session_id: local-b14ba7ef814b8479d5b8238fd79d83c845bb8ed4dbd93bc10e60a97cbfbd5ea2
importance: 3
confidence: 1
---
# Summary

The user executed a shell command to query the AgentMemory replay API and aggregate session counts by project path. This identifies which directories contain the highest concentration of agent activity.

## Facts
- Total sessions recorded: 10073
- Most frequent project: /Users/davec/Library/Application Support/Kilo Desktop/plugins/kilo-server/runtime (5444 sessions)
- Second most frequent: /Users/davec/.hermes (1215 sessions)
- Authentication used Bearer token from ~/.agentmemory/.env

## Concepts
- agent memory replay
- session telemetry
- data aggregation

## Files
- `~/.agentmemory/.env`

_Importance: 3 · Confidence: 1_
