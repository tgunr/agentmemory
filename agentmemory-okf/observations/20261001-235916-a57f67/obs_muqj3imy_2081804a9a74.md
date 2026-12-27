---
type: FileRead
title: Read Hermes config quick_commands section
description: lines 881-910 of /Users/davec/.hermes/config.yaml
resource: agentmemory://observation/obs_muqj3imy_2081804a9a74
tags: ["YAML configuration", "Hermes agent quick commands", "exec command mapping", "fileread"]
timestamp: 2026-10-02T05:34:37.592119+00:00
source: agentmemory
session_id: 20261001_235916_a57f67
importance: 3
confidence: 1
---
# Summary

Read a portion of the Hermes AI agent configuration file showing the quick_commands section with nine exec-type commands mapped to Python and Bash scripts. The read was truncated at line 910 of 1191 total lines, indicating more commands follow. This reveals how the agent maps slash commands to executable scripts for tasks like memory search, code classification, and model switching.

## Facts
- File path: /Users/davec/.hermes/config.yaml
- Total lines: 1191, file size: 29074 bytes
- Read lines 881-910 (truncated, offset=911 to continue)
- quick_commands section contains exec-type commands: action, am, apply, apply-show, classify, coding, general, llamacpp-swap, mini-restore
- Example commands: python3 ~/.hermes/scripts/action.py \"$1\", python3 ~/.hermes/scripts/am.py \"$@\", python3 ~/sources/hermes-knowledge/skills/autonomous-ai-agents/classify/scripts/classify.py \"$1\"
- am command description: Search/query the local AgentMemory instance

## Concepts
- YAML configuration
- Hermes agent quick commands
- exec command mapping

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 3 · Confidence: 1_
