---
type: CommandRun
title: List hermes-agent references directory returned empty
description: Terminal command listing ~/.hermes/shared-skills/autonomous-ai-agents/hermes-agent/references/
resource: agentmemory://observation/obs_mxyhe4nl_62ceb253c989
tags: ["directory listing", "terminal command", "hermes-agent references", "commandrun"]
timestamp: 2026-12-22T09:08:09.873910+00:00
source: agentmemory
session_id: local-0ad6f475ac011bed4ea9d83ca9a9035df4f9327266e31a75c3efa22adec77a00
importance: 2
confidence: 1
---
# Summary

A terminal command attempted to list the references directory for the hermes-agent shared skill but returned no output, indicating the directory is empty or does not exist. The command succeeded without error (exit code 0), suggesting the directory path exists but contains no files, or stderr was suppressed and the directory simply has no entries. This observation is part of tool call tracking for task local-0ad6f475ac011bed4ea9d83ca9a9035df4f9327266e31a75c3efa22adec77a00.

## Facts
- Command: ls ~/.hermes/shared-skills/autonomous-ai-agents/hermes-agent/references/ 2>/dev/null | head -40
- Exit code: 0
- Output: empty string
- Error: null
- Duration: 102ms
- Tool: terminal
- Task ID: local-0ad6f475ac011bed4ea9d83ca9a9035df4f9327266e31a75c3efa22adec77a00

## Concepts
- directory listing
- terminal command
- hermes-agent references

## Files
- `~/.hermes/shared-skills/autonomous-ai-agents/hermes-agent/references/`

_Importance: 2 · Confidence: 1_
