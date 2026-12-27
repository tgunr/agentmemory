---
type: FileRead
title: Hermes config.yaml quick commands section
description: Read /Users/davec/.hermes/profiles/default/config.yaml, lines 1-20 of 346
resource: agentmemory://observation/obs_mtf2hc84_76cd6f82b85a
tags: ["Hermes configuration", "quick commands", "Python script execution", "fileread"]
timestamp: 2026-08-30T00:24:18.719049+00:00
source: agentmemory
session_id: 20260829_191803_7233ac
importance: 3
confidence: 1
---
# Summary

Read the first 20 lines of the Hermes profile config.yaml, revealing the command_allowlist and quick_commands mapping four named actions (route, classify, optimize, session-transfer) to Python scripts under ~/.hermes/skills/. The file is much larger (346 lines) and was truncated, so additional configuration exists beyond line 20.

## Facts
- Config file path: /Users/davec/.hermes/profiles/default/config.yaml
- File size: 10194 bytes, total lines: 346, output truncated at line 20
- command_allowlist includes: shell command via -c/-lc flag
- Quick command "route" executes ~/.hermes/skills/autonomous-ai-agents/model-selection-routing/scripts/router.py "$1" as exec
- Quick command "classify" executes ~/.hermes/skills/autonomous-ai-agents/classify/scripts/classify.py "$1" as exec
- Quick command "optimize" executes ~/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py "$1" as exec
- Quick command "session-transfer" executes ~/.hermes/skills/rare/session-transfer/scripts/transfer_session.py "$@" as exec

## Concepts
- Hermes configuration
- quick commands
- Python script execution

## Files
- `/Users/davec/.hermes/profiles/default/config.yaml`

_Importance: 3 · Confidence: 1_
