---
type: CommandRun
title: Read Hermes config.yaml lines 1-12
description: Inspected /Users/davec/.hermes/profiles/default/config.yaml via terminal()
resource: agentmemory://observation/obs_mta77kl4_033c1d5b9e2e
tags: ["YAML configuration", "Hermes CLI quick_commands", "config.yaml", "commandrun"]
timestamp: 2026-08-26T14:37:50.197420+00:00
source: agentmemory
session_id: 20260826_091205_22c9a1
importance: 2
confidence: 1
---
# Summary

The agent read the first twelve lines of the default Hermes profile config.yaml to inspect its command allowlist and quick_commands section. The output reveals route, classify, and optimize quick commands, each executing a Python script under ~/.hermes/skills/autonomous-ai-agents/.

## Facts
- Executed sed -n '1,12p' on /Users/davec/.hermes/profiles/default/config.yaml using hermes_tools.terminal
- Output shows command_allowlist entry: shell command via -c/-lc flag
- quick_commands defines route, classify, and optimize entries, each mapped to python3 script paths under ~/.hermes/skills/autonomous-ai-agents/
- Command completed with exit_code 0 in 14.92 seconds, 367 bytes captured

## Concepts
- YAML configuration
- Hermes CLI quick_commands
- config.yaml

## Files
- `/Users/davec/.hermes/profiles/default/config.yaml`

_Importance: 2 · Confidence: 1_
