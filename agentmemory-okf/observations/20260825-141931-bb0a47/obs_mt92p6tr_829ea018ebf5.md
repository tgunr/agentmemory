---
type: CommandRun
title: Port scan found no conflicting ports 8080/8083
description: grep across local model server configs and scripts returned __ALL_CLEAN__
resource: agentmemory://observation/obs_mt92p6tr_829ea018ebf5
tags: ["port configuration audit", "local model server", "grep pattern", "commandrun"]
timestamp: 2026-08-25T19:43:47.916273+00:00
source: agentmemory
session_id: 20260825_141931_bb0a47
importance: 2
confidence: 1
---
# Summary

A grep audit checked local model server configuration, scripts, a launch agent, and skill docs for hard-coded ports 8080 or 8083. The clean result indicates those specific port bindings are absent from the inspected files, supporting the expected port configuration.

## Facts
- Command searched for the regex pattern :808[03], matching ports 8080 and 8083, across seven specified files.
- Inspected files included Hermes profile configs, turboquant-mlx scripts, a LaunchAgent plist, and skill documentation.
- Output was __ALL_CLEAN__ with exit_code 0 and no error.
- No occurrences of :8080 or :8083 were found in the inspected paths.

## Concepts
- port configuration audit
- local model server
- grep pattern

## Files
- `/Users/davec/.hermes/profiles/develop/config.yaml`
- `/Users/davec/.hermes/profiles/ollama/config.yaml`
- `/Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh`
- `/Users/davec/MCP_Local/turboquant-mlx-work/wire_profiles.py`
- `/Users/davec/Library/LaunchAgents/com.turboquant.serve.plist`
- `/Users/davec/.hermes/skills/autonomous-ai-agents/local-model-providers/SKILL.md`
- `/Users/davec/.hermes/skills/autonomous-ai-agents/local-model-providers/references/turboquant-mlx.md`

_Importance: 2 · Confidence: 1_
