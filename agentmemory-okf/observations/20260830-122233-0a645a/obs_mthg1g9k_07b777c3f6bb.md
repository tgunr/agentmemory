---
type: subagent
title: Memory entry replaced: Hermes MCP config and reload facts
description: Condensed notes on config path, reload command, and user UI preference
resource: agentmemory://observation/obs_mthg1g9k_07b777c3f6bb
tags: ["MCP configuration reload", "Hermes config path resolution", "自我修复 MCP", "subagent"]
timestamp: 2026-08-31T16:19:24.436238+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 5
confidence: 1
---
# Summary

A memory entry was replaced with condensed configuration facts about Hermes Desktop MCP. The update removed detailed implementation notes about get_hermes_home() and apply_classify.py while preserving core facts: config lives at HERMES_HOME/config.yaml (not profiles subpath), reload uses `/reload-mcp now`, and the user prefers panel UI self-fixes over agent edits.

## Facts
- Desktop MCP + agent read HERMES_HOME/config.yaml, not profiles/<name> subpath
- Root config.yaml is live (verified gateway runs with HERMES_HOME==~ and no HERMES_PROFILE)
- MCP reload via `/reload-mcp now` in chat, not `hermes mcp reload`
- User prefers self-fixing MCP via panel UI over agent config edits when both paths exist
- Memory usage: 77% — 3,179/4,096 chars, entry count: 11

## Concepts
- MCP configuration reload
- Hermes config path resolution
- 自我修复 MCP

## Files
- `HERMES_HOME/config.yaml`
- `classify/scripts/_hermes_home.py`
- `classify/apply_classify.py`

_Importance: 5 · Confidence: 1_
