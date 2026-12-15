---
type: Error
title: Failed to update agent memory via curl
description: Attempting to log profile rename and cron bug entries
resource: agentmemory://observation/obs_mt8zd33q_248d59c4f0c6
tags: ["agent memory", "JSON schema error", "profile rename", "cron drift_skip", "hermes", "error"]
timestamp: 2026-08-25T18:10:24.371028+00:00
source: agentmemory
session_id: 20260825_122540_dae1d0
importance: 5
confidence: 1
---
# Summary

The agent attempted to record two important workflow/bug notes into the agent memory via a curl command. The operation failed because the 'files' field in the JSON payload was provided as a string instead of an array, causing the memory service to reject the updates.

## Facts
- Two POST requests were made to http://localhost:3111/agentmemory/remember
- Both requests failed with error: "files must be an array"
- HTTP response code was 201 despite the application-level error

## Concepts
- agent memory
- JSON schema error
- profile rename
- cron drift_skip
- hermes

## Files
- `~/Library/LaunchAgents/ai.hermes.gateway-ollama.plist`
- `~/.hermes/scripts/unfinished_session_audit.py`
- `~/.hermes/skills/configuration/hermes-config-layering/SKILL.md`
- `~/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
