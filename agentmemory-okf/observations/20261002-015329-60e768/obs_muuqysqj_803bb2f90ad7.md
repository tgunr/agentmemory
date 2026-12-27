---
type: FileRead
title: Read dispatch-paths.md quick_commands reference
description: Lines 68-78 of dispatch-paths.md reference file
resource: agentmemory://observation/obs_muuqysqj_803bb2f90ad7
tags: ["quick_commands configuration", "dispatch paths", "YAML configuration reference", "fileread"]
timestamp: 2026-10-05T04:25:59.033339+00:00
source: agentmemory
session_id: 20261002_015329_60e768
importance: 3
confidence: 1
---
# Summary

Read lines 68-78 of the dispatch-paths.md reference file, which documents the quick_commands configuration keys used by the Hermes slash command dispatch system. The section describes the command and type keys, with an example YAML configuration for an optimize command. This matters because it defines how slash commands map to executable shell commands in the dispatch system.

## Facts
- Documented key: quick_commands.<name>.command (the shell command string)
- Documented key: quick_commands.<name>.type (must be "exec" for these paths to apply)
- Example YAML shows quick_commands.optimize with command python3 ~/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py "$1" and type exec
- File has 78 total lines, size 4333 bytes, not truncated

## Concepts
- quick_commands configuration
- dispatch paths
- YAML configuration reference

## Files
- `/Users/davec/.hermes/skills/hermes-slash-command-dispatch/references/dispatch-paths.md`

_Importance: 3 · Confidence: 1_
